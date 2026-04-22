처음 Spring Security를 붙이면 보통 설정 파일보다 로그가 더 먼저 사람을 당황하게 만든다.

필터를 직접 몇 개 추가한 기억도 없는데, 애플리케이션을 띄우면 `SecurityContextHolderFilter`, `CsrfFilter`, `ExceptionTranslationFilter`, `AuthorizationFilter` 같은 이름이 한꺼번에 보인다. 이때 가장 먼저 드는 질문은 대체 비슷하다.

> "내 요청은 어디서부터 Spring Security에게 잡히는 걸까?"

이 문서는 그 질문에 답하기 위해 작성한 블로그형 정리다. 인증 아키텍처를 깊게 파기 전에, 먼저 Servlet 기반 애플리케이션에서 요청이 어떤 경로로 흘러가는지부터 잡는다.

## 왜 이 구조를 먼저 알아야 할까

Spring Security를 쓰다가 막히는 지점은 생각보다 자주 컨트롤러 바깥에서 발생한다.

예를 들면 이런 경우다.

- 컨트롤러는 타지도 않았는데 응답이 `401`이나 `403`으로 끝난다.
- CORS preflight 요청이 예상보다 이른 시점에 실패한다.
- 커스텀 필터를 추가했는데 너무 빨리, 혹은 너무 늦게 실행된다.
- `/api/**`와 `/admin/**`에 서로 다른 정책을 주고 싶은데 체인 선택이 꼬인다.

즉, Spring Security를 이해한다는 것은 단순히 "인증이 된다"를 넘어서, 요청이 필터 체인에서 어떻게 처리되는지까지 보는 일에 가깝다.

<br />

---

## 큰 그림부터 보면

가장 먼저 머릿속에 넣어둘 흐름은 아래 한 줄이면 충분하다.

```text
클라이언트 요청
-> Servlet Container Filter Chain
-> DelegatingFilterProxy
-> FilterChainProxy
-> SecurityFilterChain
-> Security Filters
-> DispatcherServlet
-> Controller
```

이 흐름을 보면 Spring Security가 "갑자기 어딘가에서 튀어나오는 기능"이 아니라, Servlet 필터 체인 위에 얹혀 동작하는 보안 계층이라는 점이 보인다.

조금 더 짧게 말하면 이렇다.

> 컨테이너가 먼저 요청을 받고, 그다음 Spring Security가 자신의 필터 체인으로 요청을 넘겨받는다.

<br />

---

## 구성 요소를 이야기처럼 보면

각 구성 요소를 역할 단위로 나누면 구조가 훨씬 덜 추상적으로 느껴진다.

| 구성 요소 | 역할 |
| --- | --- |
| Servlet Container Filter Chain | 서블릿 컨테이너가 관리하는 바깥 필터 체인 |
| DelegatingFilterProxy | 컨테이너 필터와 Spring Bean 사이를 연결하는 프록시 |
| FilterChainProxy | 현재 요청에 맞는 `SecurityFilterChain`을 선택하는 진입점 |
| SecurityFilterChain | 특정 요청에 적용할 보안 필터 묶음 |
| Security Filters | 인증, 예외 처리, 인가를 실제로 수행하는 필터들 |

여기서 핵심은 `DelegatingFilterProxy`와 `FilterChainProxy`의 역할을 분리해서 보는 것이다.

`DelegatingFilterProxy`는 이름만 보면 복잡해 보이지만, 실제로는 "이 요청을 Spring Security 쪽으로 넘겨주는 연결점"에 가깝다. 반대로 실제 보안 처리를 주도하는 쪽은 `FilterChainProxy`다.

그래서 로그를 보다가 `springSecurityFilterChain`이라는 이름을 만나면, 그 뒤에서 실제로 여러 `SecurityFilterChain`과 보안 필터들이 움직이고 있다고 이해하면 된다.

<br />

---

## 요청 하나를 따라가 보면

예를 들어 `GET /api/orders/1` 요청이 들어왔다고 가정해보자.

먼저 요청은 톰캣 같은 Servlet 컨테이너의 필터 체인을 지난다. 인코딩, 로깅, CORS 같은 일반 필터가 이 바깥쪽에 위치할 수 있다.

그다음 요청은 `DelegatingFilterProxy`에 도달한다. 이 프록시는 직접 인증이나 인가를 처리하지 않는다. 대신 Spring Bean인 `springSecurityFilterChain`에게 제어를 넘긴다.

실질적인 판단은 이제 `FilterChainProxy`가 맡는다. 이 컴포넌트는 현재 요청 경로를 보고, 등록된 여러 `SecurityFilterChain` 중 첫 번째로 매칭되는 체인을 선택한다.

예를 들면 이런 설정이다.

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

이 경우 `/api/orders/1`은 `apiChain`으로 들어간다. 그리고 그 체인 안에 포함된 보안 필터들이 정해진 순서대로 실행된다.

보통 여기에서 이런 필터들을 만나게 된다.

- `SecurityContextHolderFilter`
- `UsernamePasswordAuthenticationFilter`
- `AnonymousAuthenticationFilter`
- `ExceptionTranslationFilter`
- `AuthorizationFilter`

모든 보안 필터를 통과하면 그제야 요청은 `DispatcherServlet`과 컨트롤러로 넘어간다.

즉, 컨트롤러가 호출되지 않았다면 원인은 컨트롤러 코드보다 필터 체인에 있을 가능성이 훨씬 높다.

<br />

---

## 커스텀 필터는 어디에 끼워야 할까

Spring Security를 실제로 다루기 시작하면 결국 커스텀 필터 위치를 고민하게 된다.

대표적인 설정이 이 형태다.

```java
http.addFilterBefore(customFilter, UsernamePasswordAuthenticationFilter.class);
```

이 한 줄은 단순해 보이지만, 기준 필터를 이해하지 못하면 거의 외우는 설정이 된다.

필터 위치를 판단할 때는 아래 정도만 먼저 보면 된다.

| 질문 | 판단 기준 |
| --- | --- |
| 이 필터가 인증을 생성하는가 | 인가 전에 실행되어야 한다 |
| 이 필터가 인증된 사용자 정보를 읽는가 | 인증 이후에 실행되어야 한다 |
| 예외를 `401`이나 `403`으로 다루고 싶은가 | `ExceptionTranslationFilter`와의 상대 위치가 중요하다 |

예를 들어 JWT를 읽어 `Authentication`을 만드는 필터라면 보통 인가 판단보다 먼저 실행되어야 한다. 반대로 인증 결과를 바탕으로 테넌트 접근 권한을 검증하는 필터라면, 인증이 끝난 뒤에 두는 편이 자연스럽다.

이 구조를 알고 나면 `addFilterBefore`, `addFilterAfter`가 더 이상 감으로 넣는 설정이 아니라, 의도를 가진 설계가 된다.

<br />

---

## 자주 막히는 지점은 정해져 있다

Servlet 아키텍처를 이해하고 나면, 문제가 생겼을 때 먼저 볼 지점도 비교적 선명해진다.

| 증상 | 먼저 볼 곳 |
| --- | --- |
| 요청이 `401`이나 `403`으로 끝난다 | 선택된 `SecurityFilterChain`과 예외 처리 흐름 |
| CORS preflight가 실패한다 | 컨테이너 필터와 보안 필터의 순서 |
| `/api/**`인데 웹 로그인 규칙이 적용된다 | 체인 순서와 matcher 범위 |
| 커스텀 필터가 예상과 다르게 실행된다 | `addFilterBefore` 또는 `addFilterAfter` 기준점 |
| 필터가 두 번 실행된다 | 컨테이너 레벨 중복 등록 여부 |

특히 커스텀 필터를 Spring Bean으로 만들었다면, 컨테이너 필터로도 동시에 등록되지 않았는지 확인할 필요가 있다.

```java
@Bean
FilterRegistrationBean<CustomFilter> customFilterRegistration(CustomFilter filter) {
    FilterRegistrationBean<CustomFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

이 설정이 빠지면 같은 필터가 컨테이너 체인과 보안 체인에서 각각 한 번씩 실행될 수 있다.

<br />

---

## 디버깅할 때는 이 세 가지만 먼저 본다

이 영역을 디버깅할 때는 설명보다 확인 순서가 더 중요하다.

나는 보통 아래 세 가지부터 본다.

1. 어떤 `SecurityFilterChain`이 현재 요청에 매칭됐는가
2. 그 체인 안에 어떤 필터가 어떤 순서로 서 있는가
3. 현재 요청 시점의 `SecurityContext`에 어떤 인증 정보가 들어 있는가

로그 레벨을 먼저 올리면 대부분의 단서는 빠르게 잡힌다.

```properties
logging.level.org.springframework.security=DEBUG
```

필요하면 `FilterChainProxy`가 관리하는 체인 목록을 직접 찍어서 확인해도 된다. 중요한 건 "무슨 설정을 넣었는가"보다 "실제로 어떤 체인이 선택되어 어떤 필터가 실행됐는가"를 보는 것이다.

<br />

---

## 정리

Spring Security Servlet 아키텍처를 한 문장으로 줄이면 이렇다.

> 요청은 먼저 컨테이너 필터 체인을 지나고, 그다음 Spring Security가 선택한 `SecurityFilterChain` 안에서 인증과 인가를 처리한 뒤 애플리케이션 코드로 들어간다.

이 구조만 머릿속에 잡히면, 이후에 보게 될 인증 아키텍처나 예외 처리 흐름도 훨씬 덜 어렵게 느껴진다.

Spring Security를 "설정이 많고 복잡한 프레임워크"로만 보기보다, 요청 파이프라인 위에서 역할이 분리된 필터 집합으로 이해하기 시작하는 지점이 바로 여기다.
