Spring Security에서 인가는 “현재 사용자가 이 요청을 처리할 수 있는가”를 결정하는 단계입니다.

인증이 끝났다고 해서 요청이 곧바로 애플리케이션으로 들어가는 것은 아닙니다. 현재 요청 경로와 인증 객체가 가진 authority를 기준으로 한 번 더 접근 가능 여부를 판단합니다. 이 구조를 먼저 잡아 두면 `403`이 왜 발생하는지, `authorizeHttpRequests`가 실제로 무엇을 구성하는지, `hasRole`과 `hasAuthority`가 어디서 쓰이는지가 한 흐름으로 보입니다.

<br />

---

## 한눈에 보기

먼저 아래 다섯 가지를 기준으로 보면 요청 인가 구조를 빠르게 잡을 수 있습니다.

- `AuthorizationFilter`가 요청 인가의 진입점입니다.
- `AuthorizationManager`가 최종 접근 허용/거부를 판단합니다.
- `authorizeHttpRequests`는 요청 단위 규칙을 선언하는 DSL입니다.
- 인가가 거부되면 `AccessDeniedException` 흐름으로 이어집니다.
- 권한 표현식은 결국 `Authentication` 안의 authority 문자열과 비교됩니다.

요청 인가 흐름은 아래와 같습니다.

```text
SecurityContextHolder의 Authentication
-> AuthorizationFilter
-> AuthorizationManager
-> 허용 또는 거부
-> 거부 시 AccessDeniedException
```

<br />

---

## 소개

Spring Security 공식 문서는 최근 요청 인가의 중심을 `AuthorizationFilter`와 `AuthorizationManager` 기준으로 설명합니다. 예전처럼 `AccessDecisionManager`, `AccessDecisionVoter`를 먼저 외우는 것보다, “누가 최종 접근 결정을 내리는가”를 먼저 보는 편이 현재 구조와 더 잘 맞습니다.

즉, 요청 인가는 아래 질문에 대한 답입니다.

- 현재 사용자는 누구인가
- 현재 요청은 어떤 규칙에 매칭되는가
- 이 사용자가 이 규칙을 통과할 수 있는가

이 판단은 컨트롤러 안의 `if` 문으로 처리되는 것이 아니라, 보안 필터 체인 안에서 먼저 끝납니다.

<br />

---

## 핵심 구성 요소

| 구성 요소 | 역할 | 확인할 점 |
| --- | --- | --- |
| `AuthorizationFilter` | 요청 인가를 시작합니다 | 현재 요청과 인증 정보를 묶어 판단 단계로 넘깁니다 |
| `AuthorizationManager` | 최종 접근 결정을 내립니다 | 허용, 거부, 또는 규칙에 따른 결과를 반환합니다 |
| `authorizeHttpRequests` | URL 단위 요청 인가 DSL입니다 | 요청 패턴별 규칙을 선언형으로 구성합니다 |
| `AccessDeniedException` | 인가 거부 예외입니다 | 이후 표준 보안 응답 흐름으로 연결됩니다 |
| `hasRole` / `hasAuthority` | 대표적인 권한 표현식입니다 | 실제 비교 대상 문자열이 무엇인지 봐야 합니다 |

이 구조를 먼저 잡아야 하는 이유도 분명합니다.

- 인증은 성공했는데 `403`이 발생합니다.
- `permitAll()`을 줬다고 생각했는데 요청이 막힙니다.
- 커스텀 필터가 인가 이전인지 이후인지 헷갈립니다.
- `hasRole("ADMIN")`인데 기대한 대로 동작하지 않습니다.

위 문제들은 대부분 이 구조 안에서 설명됩니다.

<br />

---

## 요청 인가 흐름

1. **현재 인증 정보를 읽을 준비를 합니다**  
   `AuthorizationFilter`는 `SecurityContextHolder` 안의 `Authentication`을 기준으로 인가를 시작할 준비를 합니다.

2. **현재 요청과 인증 정보를 `AuthorizationManager`에 전달합니다**  
   요청 경로, 매칭 규칙, 현재 사용자의 authority를 함께 보고 허용 여부를 판단합니다.

3. **인가가 거부되면 예외가 발생합니다**  
   허용되지 않은 요청은 `AccessDeniedException`으로 이어지고, 이후 필터 체인 안의 표준 보안 예외 흐름에서 처리됩니다.

4. **허용되면 다음 필터나 애플리케이션으로 진행합니다**  
   인가를 통과한 요청만 이후 `DispatcherServlet`과 컨트롤러로 넘어갑니다.

중요한 점은 인가가 “컨트롤러 진입 뒤의 세부 검사”가 아니라, 요청이 애플리케이션 깊숙이 들어오기 전에 이루어지는 마지막 보안 판단에 가깝다는 점입니다.

<br />

---

## `AuthorizationManager`를 어떻게 이해할 것인가

현재 Spring Security 문서 흐름에서는 `AuthorizationManager`를 중심으로 이해하는 편이 가장 단순합니다.

| 예전 관점 | 현재 관점 |
| --- | --- |
| voter, decision manager 중심 | authorization manager 중심 |
| 메타데이터와 여러 결정기 조합 | 더 단순한 최종 판단 인터페이스 |
| 요청 인가와 메서드 인가를 따로 외움 | 같은 판단 모델로 이어서 이해 가능 |

실무에서 이 변화가 주는 의미는 분명합니다.

- 요청 인가와 메서드 인가를 더 같은 그림 안에서 볼 수 있습니다.
- 인가 구조를 “누가 최종 결정하는가” 중심으로 설명하기 쉬워집니다.
- 예전 문서와 현재 문서를 읽을 때 용어 차이를 덜 헷갈리게 됩니다.

즉, 인가는 권한 표현식 몇 개를 외우는 문제보다, 최종 판단 구조를 이해하는 문제에 가깝습니다.

<br />

---

## `authorizeHttpRequests`와 요청 규칙

요청 수준 인가는 보통 아래 DSL로 구성합니다.

```java
http.authorizeHttpRequests(authorize -> authorize
    .requestMatchers("/admin/**").hasRole("ADMIN")
    .requestMatchers("/public/**").permitAll()
    .anyRequest().authenticated()
);
```

이 방식이 중요한 이유는 아래와 같습니다.

- URL 패턴별 보안 규칙을 선언형으로 읽을 수 있습니다.
- 현재 문서 흐름과 맞는 `AuthorizationManager` 기반 구조를 사용합니다.
- 인증 이후 요청 인가가 어디에서 끝나는지 추적하기 쉬워집니다.

읽을 때는 아래처럼 해석하면 됩니다.

- `/admin/**`는 관리자 역할이 필요합니다.
- `/public/**`는 누구나 접근할 수 있습니다.
- 나머지 요청은 최소한 인증은 되어 있어야 합니다.

즉, 요청 인가는 “라우팅처럼 생겼지만 보안 규칙을 선언하는 계층”으로 보는 편이 맞습니다.

<br />

---

## `AuthorizationFilter`는 왜 뒤쪽에 위치하는가

Spring Security 문서는 `AuthorizationFilter`를 기본적으로 필터 체인의 마지막에 가까운 위치로 설명합니다.

이 배치가 자연스러운 이유는 아래와 같습니다.

- 인증 필터가 먼저 실행되어야 현재 사용자를 알 수 있습니다.
- exploit protection 같은 보안 처리도 먼저 끝나는 편이 자연스럽습니다.
- 인가는 “이 요청을 최종적으로 통과시킬 것인가”를 판단하는 마지막 단계에 가깝습니다.

따라서 커스텀 필터를 설계할 때도 이 위치 감각이 중요합니다.

- 인증을 새로 만드는 필터라면 인가 전에 있어야 합니다.
- 인증 결과를 읽기만 하는 필터라면 인가 전후의 의미를 분명히 정해야 합니다.

즉, 인가 구조를 이해하면 커스텀 필터 위치 문제도 함께 정리됩니다.

<br />

---

## 인가와 권한 표현식

실무에서 가장 자주 보는 요청 인가 표현식은 아래와 같습니다.

- `authenticated()`
- `permitAll()`
- `denyAll()`
- `hasAuthority(...)`
- `hasRole(...)`

이 표현식들은 결국 현재 `Authentication`의 authority 문자열과 요청 규칙 비교로 귀결됩니다.

여기서 특히 자주 헷갈리는 지점은 아래입니다.

- `hasRole("ADMIN")`은 내부적으로 `ROLE_ADMIN`을 기대합니다.
- `hasAuthority("ADMIN")`은 문자열 `ADMIN`을 그대로 비교합니다.

즉, 표현식만 보는 것이 아니라 현재 authority 문자열이 어떻게 저장되는지를 함께 봐야 합니다.

<br />

---

## 자주 발생하는 문제

### 1. 인증은 성공했는데 `403`이 발생합니다

이 경우는 인증 문제보다 인가 규칙과 authority 문자열이 맞지 않는 경우가 많습니다.

### 2. `hasRole("ADMIN")`인데 실제 권한은 `ADMIN`만 저장돼 있습니다

기본 접두사 `ROLE_` 규칙 때문에 기대와 다른 결과가 나올 수 있습니다.

### 3. 커스텀 필터 위치를 잘못 잡았습니다

인가 전에 실행되는 필터인지, 인가 뒤에 의미가 있는 필터인지 구분해야 합니다.

### 4. 예외를 직접 삼켜서 표준 보안 응답이 깨집니다

인가 거부는 `AccessDeniedException`과 보안 예외 처리 흐름으로 보내는 편이 자연스럽습니다.

<br />

---

## 점검 질문

1. 현재 요청 인가 규칙은 어디에서 선언되는가
2. 현재 사용자의 실제 authority 문자열은 무엇인가
3. `403`의 원인이 인증 실패가 아니라 인가 실패는 아닌가
4. 현재 커스텀 필터는 `AuthorizationFilter` 이전에 있어야 하는가
5. 예전 voter 중심 개념으로만 구조를 이해하고 있지는 않은가

<br />

---

## 정리

Spring Security 인가는 요청과 현재 인증 상태를 바탕으로 접근 가능 여부를 최종 판단하는 단계입니다.

- `AuthorizationFilter`가 요청 인가를 시작합니다.
- `AuthorizationManager`가 최종 접근 결정을 내립니다.
- `authorizeHttpRequests`가 현재 요청 인가 DSL의 중심입니다.
- 거부 시 `AccessDeniedException` 흐름으로 이어집니다.
- 권한 표현식은 결국 authority 문자열 설계와 연결됩니다.

즉, 인가는 “권한 어노테이션 몇 개”가 아니라 “현재 요청과 인증 상태를 어떤 규칙으로 최종 판단하는가”를 구조적으로 이해하는 편이 맞습니다.

<br />

---

## 참고자료

- [Spring Security 6.5 Authorization Architecture](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/architecture.html)
- [Spring Security 6.5 Authorize HttpServletRequests](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/authorize-http-requests.html)
- [Spring Security 6.5 Method Security](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/method-security.html)
