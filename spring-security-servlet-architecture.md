Spring Security를 처음 볼 때 자주 막히는 지점은 설정 문법보다 구조입니다.

요청이 어디서 시작되고, 어떤 컴포넌트가 체인을 선택하며, 어느 시점에 인증과 인가가 처리되는지가 분명하지 않으면 `401`, `403`, CORS, 커스텀 필터 문제가 서로 다른 현상처럼 보이기 쉽습니다.

<br />

---

## 한눈에 보기

먼저 아래 세 가지를 기준으로 보면 전체 구조를 빠르게 잡을 수 있습니다.

- 컨테이너 필터와 Spring Security 필터는 같은 계층이 아닙니다.
- Spring Security는 요청마다 `SecurityFilterChain` 하나를 선택합니다.
- 커스텀 필터 문제는 대부분 인증 전인지, 인증 후인지로 정리할 수 있습니다.

요청 흐름은 아래와 같습니다.

```text
클라이언트 요청
-> Servlet Container Filter Chain
-> DelegatingFilterProxy
-> FilterChainProxy
-> SecurityFilterChain 선택
-> 보안 필터 실행
-> DispatcherServlet / Controller
```

<br />

---

## 소개

Spring Security는 모든 보안 작업을 처리하는 단일 필터가 아닙니다.

Spring Security는 프록시 뒤에 구성된 여러 필터 집합이며, 요청마다 선택된 필터 체인을 통해 적용됩니다. 이 구조가 분명하지 않으면 요청이 왜 `401` 또는 `403`으로 끝나는지, CORS preflight 요청이 왜 컨트롤러에 도달하기 전에 실패하는지, 커스텀 인증 필터가 왜 예상과 다른 시점에 실행되는지를 설명하기 어려워집니다.

이 문서는 Servlet 기반 애플리케이션에서 요청이 어떤 경로를 지나가는지, `DelegatingFilterProxy`, `FilterChainProxy`, `SecurityFilterChain`이 각각 어떤 역할을 맡는지, 그리고 커스텀 필터를 어디에 배치해야 하는지를 구조 중심으로 정리합니다. 특히 `FilterChainProxy`가 단순히 필터를 호출하는 것에 그치지 않고 `HttpFirewall` 적용과 `SecurityContext` 정리까지 담당한다는 점도 함께 봅니다.

<br />

---

## 전체 구조

```mermaid
flowchart TD
    client["클라이언트 요청"]:::primary
    container["Servlet Container <br /> Filter Chain"]:::primary
    proxy["DelegatingFilterProxy"]:::accent
    chainProxy["FilterChainProxy"]:::accent
    chain["SecurityFilterChain 선택"]:::accent
    app["DispatcherServlet <br /> Controller"]:::primary

    client --> container --> proxy --> chainProxy --> chain --> app

    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
```

요청은 먼저 서블릿 컨테이너가 관리하는 필터들을 지나갑니다.

그 과정에서 `DelegatingFilterProxy`를 만나면 Spring Security로 제어가 넘어가고, 실제 진입점인 `FilterChainProxy`가 현재 요청에 맞는 `SecurityFilterChain`을 선택합니다. 그 뒤 선택된 체인 안의 보안 필터들이 순서대로 실행됩니다.

이 지점에서 함께 기억할 부분은 아래와 같습니다.

- `FilterChainProxy`는 체인을 선택하는 것 외에도 `HttpFirewall`을 적용합니다.
- 요청 처리가 끝나면 `SecurityContext`를 정리해 다음 요청으로 상태가 새지 않도록 합니다.

여기서 핵심 규칙은 단순합니다.

- 여러 체인이 동시에 매칭되더라도 실제로 실행되는 체인은 첫 번째 하나입니다.

<br />

---

## 핵심 구성 요소

| 구성 요소 | 역할 | 확인할 점 |
| --- | --- | --- |
| Servlet Container Filter Chain | 웹 요청이 가장 먼저 지나는 필터 구간입니다 | 인코딩, 로깅, CORS 같은 일반 필터도 여기에 포함됩니다 |
| DelegatingFilterProxy | 컨테이너와 Spring Bean을 연결합니다 | 직접 인증하지 않고 `springSecurityFilterChain`으로 위임합니다 |
| FilterChainProxy | Spring Security의 실제 진입점입니다 | 체인 선택, 필터 실행, `HttpFirewall` 적용, `SecurityContext` 정리를 담당합니다 |
| SecurityFilterChain | 요청별 보안 정책 묶음입니다 | URL, 헤더, 요청 조건에 따라 다른 체인을 적용할 수 있습니다 |
| Security Filters | 인증과 인가를 실제로 수행합니다 | 순서에 따라 동작 의미가 달라집니다 |

이 구조를 먼저 보는 이유도 명확합니다.

- 컨트롤러까지 도달하지 않았는데 `401`이나 `403`이 발생합니다.
- CORS preflight 요청이 예상보다 앞 단계에서 실패합니다.
- JWT 필터가 중복 실행됩니다.
- `/api/**`와 `/admin/**`를 나눴는데 다른 체인이 적용됩니다.

위 문제들은 대부분 이 구조 안에서 설명됩니다.

<br />

---

## 요청 처리 경로

1. **컨테이너 필터 체인 진입**  
   요청은 톰캣 같은 서블릿 컨테이너가 관리하는 필터들을 먼저 지납니다. 이 구간에서 인코딩, 로깅, CORS 같은 일반 필터가 먼저 실행될 수 있습니다.

2. **`DelegatingFilterProxy` 진입**  
   이 필터는 요청을 Spring Security 쪽으로 전달합니다. 이 단계의 역할은 보안 판단이 아니라 연결입니다.

3. **`FilterChainProxy`의 체인 선택**  
   현재 요청에 맞는 `SecurityFilterChain`을 선택합니다. 체인이 여러 개라면 등록 순서와 matcher 조건이 결과를 결정하며, 실제로는 가장 먼저 매칭되는 체인 하나만 실행됩니다.

4. **선택된 체인의 보안 필터 실행**  
   이 구간에서 인증 객체가 만들어지고, 익명 사용자가 처리되며, 최종 인가 판단이 수행됩니다.

5. **컨트롤러 도달과 정리**  
   필터 체인을 통과하면 요청은 `DispatcherServlet`과 컨트롤러로 넘어갑니다. 응답이 끝나는 시점에는 `SecurityContext`도 정리됩니다. 이 정리 단계는 요청 간 인증 정보가 섞이지 않도록 하는 데 중요합니다.

<br />

---

## SecurityFilterChain 선택

실무에서는 보안 정책이 하나로 끝나지 않는 경우가 많습니다.

- API는 토큰 기반으로 처리합니다.
- 관리자 페이지는 세션 기반으로 처리합니다.
- 공개 페이지는 인증 없이 허용합니다.

이런 분기는 보통 여러 `SecurityFilterChain`으로 나눠서 구성합니다.

```java
@Bean
@Order(1)
SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    return http.build();
}

@Bean
@Order(2)
SecurityFilterChain webChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    return http.build();
}
```

위 설정에서는 `/api/orders` 요청이 `apiChain`으로 들어가고, 나머지 요청은 `webChain`으로 넘어갑니다.

여기서 중요한 점은 `securityMatcher`가 체인의 적용 범위를 결정한다는 것입니다. 특정 체인에 `securityMatcher("/api/**")`를 지정하면 해당 체인은 `/api/**` 요청에만 적용됩니다. 그리고 그 요청이 매칭되지 않으면 다음 체인으로 넘어갑니다.

반대로 모든 요청을 보호하려는 구조인데 마지막 기본 체인이 없다면, 매칭되지 않은 요청이 의도한 보안 정책 밖에 남을 수 있습니다. 그래서 보통은 구체적인 체인 뒤에 넓은 범위를 받는 기본 체인을 하나 두는 편이 안전합니다.

이 구간에서 자주 확인해야 하는 항목은 아래와 같습니다.

| 증상 | 먼저 확인할 항목 |
| --- | --- |
| `/api/**` 요청이 다른 체인으로 들어갑니다 | `@Order` 순서 |
| 더 구체적인 체인이 적용되지 않습니다 | 넓은 matcher가 앞에 있는지 |
| 특정 요청이 아예 보호되지 않는 것처럼 보입니다 | 마지막 기본 체인이 존재하는지 |

<br />

---

## 커스텀 필터 추가

`addFilterBefore`, `addFilterAfter`는 외워서 사용하는 API라기보다 실행 시점을 지정하는 API에 가깝습니다.

Spring Security가 제공하는 기준 메서드는 보통 아래 세 가지입니다.

- `addFilterBefore` : 기준 필터보다 앞에 둡니다.
- `addFilterAfter` : 기준 필터보다 뒤에 둡니다.
- `addFilterAt` : 특정 위치를 같은 지점으로 맞춥니다.

실무에서는 대개 `addFilterBefore`, `addFilterAfter`로 상대 위치를 지정하는 방식이 가장 읽기 쉽습니다.

먼저 아래 질문으로 필터의 역할을 구분하는 편이 좋습니다.

| 질문 | 의미 | 일반적인 판단 |
| --- | --- | --- |
| 이 필터가 인증을 새로 만드는가 | 토큰을 읽어 인증 객체를 만드는지 확인합니다 | 인가 판단보다 앞에 둡니다 |
| 이 필터가 이미 만들어진 인증을 읽는가 | 현재 사용자나 익명 사용자 여부를 읽는지 확인합니다 | 인증이 정리된 뒤에 둡니다 |
| 실패를 어떤 응답으로 바꿔야 하는가 | `401`, `403`, 리다이렉트 중 무엇으로 연결할지 봅니다 | `ExceptionTranslationFilter`와의 관계를 같이 봅니다 |

필터를 Spring Bean으로 선언했다면 컨테이너에 중복 등록되지 않도록 막는 설정도 함께 확인해야 합니다.

```java
@Bean
FilterRegistrationBean<CustomFilter> customFilterRegistration(CustomFilter filter) {
    FilterRegistrationBean<CustomFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

이 설정이 없으면 같은 필터가 컨테이너 체인과 Spring Security 체인에 모두 들어가 중복 실행될 수 있습니다.

특히 Spring Boot 환경에서는 필터 Bean이 서블릿 컨테이너에 자동 등록될 수 있으므로, Security 체인에 수동으로 넣는 필터라면 이 중복 등록 방지를 먼저 확인하는 편이 안전합니다.

<br />

---

## 자주 발생하는 문제

| 문제 | 함께 확인할 항목 |
| --- | --- |
| CORS 설정을 넣었는데 preflight가 막힙니다 | 컨테이너 필터와 Security 필터의 순서 |
| 컨트롤러까지 도달하지 않았는데 `401`, `403`이 발생합니다 | 예외가 어느 필터에서 처리되었는지 |
| `/api/**`와 `/admin/**`를 나눴는데 다른 체인이 적용됩니다 | 체인 매칭 순서와 matcher 조건 |
| 특정 URL이 보안 처리 없이 통과하는 것처럼 보입니다 | `securityMatcher` 범위와 기본 체인 존재 여부 |
| 커스텀 필터가 기대보다 이르거나 늦게 실행됩니다 | 인증 전인지, 인증 후인지 |
| 같은 필터가 두 번 실행됩니다 | 컨테이너 중복 등록 여부 |

설정 한 줄만 보고는 문제를 풀기 어려운 이유도 여기에 있습니다.

어느 체인이 선택되었는지, 인증이 이미 만들어졌는지, 예외가 어느 필터에서 변환되었는지를 함께 봐야 합니다.

여기에 더해, 현재 요청이 `HttpFirewall` 단계에서 정규화되거나 거부된 것은 아닌지도 같이 확인하면 원인 범위를 더 빨리 좁힐 수 있습니다.

<br />

---

## 점검 방법

1. 현재 요청이 어느 `SecurityFilterChain`에 매칭되었는지 확인합니다.
2. 실제 필터 목록이 어떤 순서로 구성되었는지 확인합니다.
3. 인증 객체가 언제 만들어지고 언제 비어 있는지 확인합니다.
4. 예외가 어디서 발생했고 누가 `401` 또는 `403`으로 바꿨는지 확인합니다.

실제로 자주 보는 확인 포인트는 아래와 같습니다.

- `logging.level.org.springframework.security=DEBUG`
- `FilterChainProxy#getFilterChains()`
- `SecurityContextHolder` 상태 로그
- 요청 경로별 체인 매칭 결과
- 커스텀 필터의 실제 실행 횟수

<br />

---

## 정리

이 문서에서 먼저 잡아야 할 것은 세부 필터 이름보다 구조입니다.

요청이 `DelegatingFilterProxy`를 거쳐 `FilterChainProxy`로 들어가고, 그 안에서 하나의 `SecurityFilterChain`이 선택된다는 흐름만 분명해져도 이후 인증 아키텍처, 예외 처리, CORS, 커스텀 필터 관련 문서를 훨씬 수월하게 읽을 수 있습니다.

여기에 더해 `FilterChainProxy`가 `HttpFirewall`과 `SecurityContext` 정리까지 담당하고, 체인이 첫 매칭 기준으로 선택되며, `securityMatcher` 범위를 잘못 잡으면 요청이 의도한 보호 범위 밖으로 남을 수 있다는 점까지 같이 이해하면 실제 설정을 읽고 디버깅하는 데 훨씬 유리합니다.
