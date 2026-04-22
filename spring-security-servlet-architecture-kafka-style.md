이 문서는 Servlet 기반 애플리케이션에서 Spring Security가 HTTP 요청을 어떻게 처리하는지 설명합니다.

목표는 요청 경로를 분명하게 만드는 것입니다. 컨테이너 필터 체인이 어디까지 처리하는지, Spring Security는 어디서부터 개입하는지, `SecurityFilterChain`은 어떻게 선택되는지, 커스텀 필터는 그 흐름 안에서 어디에 위치하는지를 정리합니다.

## 소개

Spring Security는 모든 보안 작업을 처리하는 단일 필터가 아닙니다.

Spring Security는 프록시 뒤에 구성된 여러 필터 집합이며, 요청마다 선택된 필터 체인을 통해 적용됩니다. 이 구조가 분명하지 않으면 요청이 왜 `401` 또는 `403`으로 끝나는지, CORS preflight 요청이 왜 컨트롤러에 도달하기 전에 실패하는지, 커스텀 인증 필터가 왜 예상과 다른 시점에 실행되는지를 설명하기 어려워집니다.

큰 흐름은 아래와 같습니다.

```text
클라이언트 요청
-> Servlet Container Filter Chain
-> DelegatingFilterProxy
-> FilterChainProxy
-> SecurityFilterChain
-> Security Filters
-> DispatcherServlet / Controller
```

<br />

---

## 요청 처리 경로

요청은 먼저 Servlet 컨테이너의 필터 체인에 진입합니다. 이 구간에는 인코딩, 로깅, CORS 같은 일반 웹 필터가 이미 포함될 수 있습니다.

요청이 `DelegatingFilterProxy`에 도달하면 제어가 Spring Security로 넘어갑니다. 이 프록시 자체가 인증이나 인가를 수행하지는 않습니다. 역할은 `springSecurityFilterChain`이라는 이름의 Spring Bean으로 요청을 위임하는 것입니다.

실제 진입점은 `FilterChainProxy`입니다. 이 컴포넌트는 현재 요청을 검사하고, 가장 먼저 매칭되는 `SecurityFilterChain`을 선택한 뒤, 그 체인에 정의된 필터들을 호출합니다.

선택된 필터들이 모두 실행되면 요청은 `DispatcherServlet`과 컨트롤러로 이어집니다. 요청이 끝나는 시점에는 Spring Security가 `SecurityContext`도 정리합니다.

<br />

---

## 핵심 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| Servlet Container Filter Chain | Spring Security가 개입하기 전에 컨테이너 수준 필터를 실행합니다 |
| DelegatingFilterProxy | Servlet 필터 세계와 Spring Bean 세계를 연결합니다 |
| FilterChainProxy | 매칭되는 `SecurityFilterChain`을 선택하고 실행합니다 |
| SecurityFilterChain | 어떤 요청에 어떤 보안 필터를 적용할지 정의합니다 |
| Security Filters | 인증, 익명 처리, 예외 변환, 인가를 수행합니다 |

이 구성 요소들을 구분해서 보는 이유는, 많은 문제가 애플리케이션 코드에 도달하기 전에 발생하기 때문입니다.

예를 들면 다음과 같습니다.

- CORS preflight 요청이 바깥 필터 체인에서 실패할 수 있습니다.
- 인증되지 않은 요청이 컨트롤러 실행 전에 거부될 수 있습니다.
- 커스텀 필터가 잘못된 기준 필터에 연결되어 예상과 다른 위치에서 실행될 수 있습니다.

<br />

---

## SecurityFilterChain 선택

Spring Security는 둘 이상의 `SecurityFilterChain`을 정의할 수 있습니다.

이 방식은 API 요청과 웹 요청을 분리하거나, 요청 패턴에 따라 서로 다른 인증 방식을 적용할 때 자주 사용됩니다.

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

이 예시에서 `/api/**` 요청은 `apiChain`이 처리합니다. 그 외 요청은 `webChain`으로 넘어갑니다.

중요한 규칙은 Spring Security가 가장 먼저 매칭되는 체인 하나만 사용한다는 점입니다. 그래서 체인 순서와 matcher 범위는 필터 정의만큼 중요합니다.

<br />

---

## 필터 순서

선택된 체인 안에서 필터는 정의된 순서대로 실행됩니다. 이 순서는 동작에 직접 영향을 줍니다.

정확한 필터 목록은 설정에 따라 달라지지만, 아래 필터들은 자주 등장합니다.

- `SecurityContextHolderFilter`
- `UsernamePasswordAuthenticationFilter`
- `AnonymousAuthenticationFilter`
- `ExceptionTranslationFilter`
- `AuthorizationFilter`

보안 설정을 읽을 때 중요한 질문은 어떤 필터가 존재하는가뿐 아니라, 그 필터가 언제 실행되는가입니다.

예를 들어 `Authentication` 객체를 만드는 필터는 인가 판단이 일어나기 전에 실행되어야 합니다. 반대로 현재 인증된 사용자를 읽는 필터는 인증 상태가 준비된 뒤, 즉 더 뒤쪽에 위치하는 편이 자연스럽습니다.

<br />

---

## 커스텀 필터 추가

커스텀 필터는 보통 기존 필터를 기준으로 앞이나 뒤에 추가합니다.

```java
http.addFilterBefore(customFilter, UsernamePasswordAuthenticationFilter.class);
```

이 설정은 기준이 되는 필터의 위치를 이해하고 있을 때만 의미가 있습니다.

커스텀 필터 위치를 결정할 때는 보통 아래 질문이면 충분합니다.

| 질문 | 의미 |
| --- | --- |
| 이 필터가 인증을 생성하는가 | 인가보다 먼저 실행되어야 합니다 |
| 이 필터가 인증된 사용자를 읽는가 | 인증이 만들어진 뒤에 실행되어야 합니다 |
| 실패를 `401`, `403`, 혹은 리다이렉트로 처리해야 하는가 | `ExceptionTranslationFilter`와의 상대 위치가 중요합니다 |

커스텀 필터를 Spring Bean으로 선언했다면, 컨테이너 수준에서 중복 등록되지 않도록 하는 것도 중요합니다.

```java
@Bean
FilterRegistrationBean<CustomFilter> customFilterRegistration(CustomFilter filter) {
    FilterRegistrationBean<CustomFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

이 보호 설정이 없으면 같은 필터가 컨테이너 체인에서 한 번, Spring Security 체인에서 다시 한 번 실행될 수 있습니다.

<br />

---

## 자주 발생하는 문제

아래 문제들은 Servlet 아키텍처를 이해하고 나면 훨씬 설명하기 쉬워집니다.

| 증상 | 먼저 확인할 위치 |
| --- | --- |
| 요청이 컨트롤러에 도달하기 전에 `401` 또는 `403`으로 끝납니다 | 보안 필터 체인과 예외 처리 흐름 |
| CORS preflight가 예상과 다르게 실패합니다 | 컨테이너 필터와 보안 통합 순서 |
| `/api/**` 요청에 잘못된 규칙이 적용됩니다 | 체인 순서와 matcher 정의 |
| 커스텀 필터가 너무 이르거나 늦게 실행됩니다 | `addFilterBefore` 또는 `addFilterAfter`의 기준 필터 |
| 필터가 두 번 실행됩니다 | 컨테이너 수준 중복 등록 |

<br />

---

## 점검 방법

이 영역을 가장 빠르게 점검하는 방법은 체인 선택, 필터 순서, 인증 상태를 함께 보는 것입니다.

유용한 확인 항목은 아래와 같습니다.

- `logging.level.org.springframework.security=DEBUG`를 활성화합니다.
- `FilterChainProxy#getFilterChains()`가 반환하는 체인 목록을 확인합니다.
- 요청 처리 중 현재 `SecurityContextHolder` 상태를 기록합니다.
- 어떤 matcher가 활성 `SecurityFilterChain`을 선택했는지 검증합니다.

<br />

---

## 정리

Servlet 애플리케이션에서 Spring Security는 요청 파이프라인으로 이해하는 것이 가장 자연스럽습니다.

컨테이너가 먼저 자체 필터를 실행하고, `DelegatingFilterProxy`가 제어를 Spring Security로 넘기면, `FilterChainProxy`가 매칭되는 `SecurityFilterChain`을 선택합니다. 그 뒤 해당 체인의 필터들이 인증과 인가를 수행한 후에야 요청이 애플리케이션 코드로 들어갑니다.

이 요청 경로가 분명해지면 인증 흐름, 예외 변환, CORS 처리, 커스텀 필터 배치 같은 주제도 훨씬 다루기 쉬워집니다.
