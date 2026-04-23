Spring Security에서 커스텀 필터를 설계할 때 가장 먼저 봐야 하는 것은 구현 코드보다 위치와 책임입니다.

필터가 인증을 직접 만드는지, 이미 인증된 사용자를 읽기만 하는지, 예외를 어느 레이어에서 처리할지, 요청당 한 번만 실행되어야 하는지를 먼저 정리하면 `addFilterBefore`, `addFilterAfter`, `OncePerRequestFilter`, 중복 등록 문제를 한 구조 안에서 설명할 수 있습니다.

<br />

---

## 한눈에 보기

먼저 아래 다섯 가지를 기준으로 보면 커스텀 필터 설계를 빠르게 잡을 수 있습니다.

- 필터는 “무엇을 하는가”보다 “언제 실행되어야 하는가”가 더 중요합니다.
- 인증을 생성하는 필터는 인가 판단보다 앞에 있어야 합니다.
- 인증 결과를 읽는 필터는 인증 이후가 자연스럽습니다.
- 대부분의 커스텀 보안 필터는 `OncePerRequestFilter`가 더 적합합니다.
- Spring Boot에서는 필터 Bean이 컨테이너에 자동 등록되어 중복 실행될 수 있습니다.

설계 흐름은 아래와 같습니다.

```text
필터 역할 정의
-> 실행 시점 결정
-> addFilterBefore / addFilterAfter / addFilterAt 선택
-> OncePerRequestFilter 여부 결정
-> 컨테이너 중복 등록 방지
```

<br />

---

## 소개

Spring Security의 커스텀 필터 문제는 대개 코드 양이 아니라 위치 선택에서 발생합니다.

같은 JWT 검증 필터라도 인증 전에 두어야 할지, 특정 인증 필터와 같은 위치에 두어야 할지, 예외를 직접 응답으로 바꿀지, `ExceptionTranslationFilter`에게 위임할지를 잘못 고르면 동작 자체가 달라집니다. 그래서 커스텀 필터는 “필요한 기능 구현”과 “필터 체인 안에서의 상대 위치 설계”를 같이 봐야 합니다.

이 문서는 `GenericFilterBean`과 `OncePerRequestFilter`의 차이, `addFilterBefore`·`addFilterAfter`·`addFilterAt`의 의미, 중복 실행과 중복 등록 문제, 예외 처리 경계를 구조 중심으로 정리합니다.

<br />

---

## 먼저 정해야 하는 질문

커스텀 필터를 넣기 전에 보통 아래 질문부터 정리하는 편이 좋습니다.

| 질문 | 의미 | 일반적인 판단 |
| --- | --- | --- |
| 이 필터가 인증을 새로 만드는가 | 토큰을 검증해 `Authentication`을 생성하는지 봅니다 | 인가 판단보다 앞에 둡니다 |
| 이 필터가 이미 인증된 사용자를 읽는가 | 현재 사용자, 테넌트, 감사 로그를 읽는지 봅니다 | 인증 이후에 둡니다 |
| 이 필터가 예외를 직접 응답으로 바꿔야 하는가 | 즉시 401/403/500을 내려야 하는지 봅니다 | `ExceptionTranslationFilter`와 경계를 같이 봅니다 |
| 이 필터가 요청당 한 번만 실행되어야 하는가 | 중복 실행이 버그가 되는지 봅니다 | 대부분 `OncePerRequestFilter`를 선택합니다 |
| Spring Bean으로 등록할 것인가 | 컨테이너 자동 등록 가능성이 있는지 봅니다 | Security 체인 전용이면 중복 등록 방지를 확인합니다 |

이 질문을 먼저 정리하면 필터 위치와 구현 방식이 거의 결정됩니다.

<br />

---

## 필터 위치 결정

Spring Security는 기준 필터를 기준으로 상대 위치를 잡는 방식이 읽기 쉽습니다.

```java
http.addFilterBefore(customFilter, UsernamePasswordAuthenticationFilter.class);
http.addFilterAfter(customFilter, AnonymousAuthenticationFilter.class);
http.addFilterAt(customFilter, UsernamePasswordAuthenticationFilter.class);
```

세 메서드의 의미는 아래와 같습니다.

| 메서드 | 의미 | 적합한 경우 |
| --- | --- | --- |
| `addFilterBefore` | 기준 필터보다 먼저 실행합니다 | 인증 객체를 미리 만들거나 요청을 선행 검사할 때 |
| `addFilterAfter` | 기준 필터보다 나중에 실행합니다 | 이미 인증된 사용자를 읽어 추가 검증할 때 |
| `addFilterAt` | 기준 필터와 같은 위치에 둡니다 | 특정 기본 필터를 대체하거나 같은 위치 의미가 필요할 때 |

실무에서는 상대 위치가 더 분명한 `addFilterBefore`, `addFilterAfter`가 보통 더 읽기 쉽습니다.

<br />

---

## OncePerRequestFilter와 GenericFilterBean

대부분의 커스텀 보안 필터는 `OncePerRequestFilter`가 더 자연스럽습니다.

이유는 단순합니다.

- 요청당 한 번만 실행되어야 하는 경우가 많습니다.
- JWT 검증, 사용자 조회, 테넌트 컨텍스트 설정은 중복 실행이 거의 항상 불리합니다.
- `HttpServletRequest`, `HttpServletResponse`를 바로 쓸 수 있어 보안 필터 문맥과 잘 맞습니다.

반대로 `GenericFilterBean`은 더 기본적인 서블릿 필터에 가깝습니다. 디스패치 타입별로 의도적으로 다른 동작을 하게 하거나, 레거시 동작을 그대로 유지해야 하는 경우가 아니라면 `OncePerRequestFilter`가 기본 선택이 되는 편이 안전합니다.

<br />

---

## 중복 실행과 중복 등록

커스텀 필터 문제는 보통 두 종류로 나뉩니다.

1. **같은 요청에서 여러 번 실행되는 문제**  
   `FORWARD`, `ERROR`, 비동기 디스패치 상황에서 중복 실행될 수 있습니다.

2. **컨테이너와 Security 체인에 동시에 등록되는 문제**  
   같은 필터 Bean이 서블릿 컨테이너 필터와 Spring Security 필터로 각각 실행될 수 있습니다.

두 번째 문제는 Spring Boot에서 특히 자주 보입니다. 필터를 Bean으로 등록하면 컨테이너가 자동 등록할 수 있기 때문입니다.

이 경우 아래 설정으로 중복 등록을 막습니다.

```java
@Bean
FilterRegistrationBean<CustomFilter> customFilterRegistration(CustomFilter filter) {
    FilterRegistrationBean<CustomFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

이 설정이 없으면 같은 필터가 컨테이너 체인에서 한 번, Spring Security 체인에서 다시 한 번 실행될 수 있습니다.

<br />

---

## 예외 처리 경계

커스텀 필터에서 예외를 어떻게 다룰지도 위치만큼 중요합니다.

- 인증/인가 예외를 Spring Security의 표준 흐름으로 보내고 싶다면 다시 던집니다.
- 일반 예외를 즉시 JSON으로 바꾸고 싶다면 필터 내부에서 응답을 직접 만들 수 있습니다.

여기서 중요한 점은 `AuthenticationException`과 `AccessDeniedException`을 무조건 삼키면 안 된다는 것입니다. 이 둘까지 모두 직접 처리하면 `ExceptionTranslationFilter`가 동작할 기회를 잃고, 기대하던 `401`, `403` 흐름이 깨질 수 있습니다.

즉, 커스텀 필터는 “무엇을 직접 처리할지”와 “무엇을 표준 보안 흐름에 맡길지”를 같이 설계해야 합니다.

<br />

---

## 자주 발생하는 문제

| 문제 | 함께 확인할 항목 |
| --- | --- |
| JWT 필터가 두 번 실행됩니다 | `OncePerRequestFilter` 여부와 컨테이너 중복 등록 여부 |
| 필터가 너무 빨리 실행되어 인증 정보가 없습니다 | 기준 필터보다 앞에 둔 것은 아닌지 |
| 필터가 너무 늦게 실행되어 인가가 이미 끝났습니다 | 기준 필터보다 뒤에 둔 것은 아닌지 |
| 인증 실패가 500으로 뭉개집니다 | 보안 예외를 필터에서 직접 삼킨 것은 아닌지 |
| 특정 경로에서는 필터가 불필요합니다 | `shouldNotFilter()`로 제외할 수 있는지 |

설정 한 줄만 보고는 문제를 풀기 어려운 이유도 여기에 있습니다.

필터 역할, 상대 위치, 예외 처리 경계, 중복 실행 가능성을 함께 봐야 합니다.

<br />

---

## 점검 방법

1. 필터가 인증 생성용인지, 인증 후 보조 처리용인지 먼저 분류합니다.
2. 기준 필터를 무엇으로 잡았는지 확인합니다.
3. `OncePerRequestFilter`가 필요한지, 디스패치별 실행이 필요한지 확인합니다.
4. 컨테이너 자동 등록이 발생하는지 확인합니다.
5. 예외를 직접 처리할지, 표준 보안 흐름으로 위임할지 확인합니다.

실제로 자주 보는 확인 포인트는 아래와 같습니다.

- `logging.level.org.springframework.security=DEBUG`
- 커스텀 필터의 실제 실행 횟수
- 현재 `SecurityContextHolder` 상태
- `FilterChainProxy#getFilterChains()` 결과
- `FilterRegistrationBean#setEnabled(false)` 적용 여부

<br />

---

## 정리

이 문서에서 먼저 잡아야 할 것은 필터 구현 코드보다 책임과 위치입니다.

커스텀 필터가 인증을 만드는지, 이미 인증된 사용자를 읽는지, 예외를 어디서 처리할지, 요청당 한 번만 실행되어야 하는지를 먼저 정리하면 `addFilterBefore`, `addFilterAfter`, `OncePerRequestFilter`, 중복 등록 방지 설정을 훨씬 명확하게 선택할 수 있습니다.

여기에 더해 Spring Boot의 자동 등록 특성과 `ExceptionTranslationFilter`와의 경계까지 같이 이해하면 커스텀 필터를 “작동하는 코드” 수준이 아니라 “안정적으로 유지되는 설계” 수준으로 가져가기 쉬워집니다.
