Spring Security를 처음 볼 때 막히는 지점은 설정 문법보다 구조다.

요청이 어디서 들어와서, 누가 체인을 고르고, 어느 시점에 인증과 인가가 처리되는지 흐름이 잡히지 않으면 `401`, `403`, CORS, 커스텀 필터 문제가 전부 따로 보인다.

> 핵심 한 줄  
> Spring Security는 "필터 하나가 모든 걸 처리하는 구조"가 아니라, 요청에 맞는 보안 체인을 골라서 실행하는 구조다.

<br />

---

## 한눈에 보기

먼저 이 세 가지만 잡고 가면 된다.

- 컨테이너 필터와 Spring Security 필터는 같은 것이 아니다.
- Spring Security는 요청마다 `SecurityFilterChain` 하나를 선택한다.
- 커스텀 필터 문제는 대부분 "인증 전인가, 인증 후인가" 문제로 정리된다.

짧게 적으면 흐름은 이렇게 본다.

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

요청은 먼저 서블릿 컨테이너가 관리하는 필터들을 지난다.

그 안에서 `DelegatingFilterProxy`를 만나면 Spring Security 쪽으로 넘어가고, 실제 진입점인 `FilterChainProxy`가 현재 요청에 맞는 `SecurityFilterChain` 하나를 고른다. 그 뒤 선택된 체인 안의 보안 필터들이 순서대로 실행된다.

여기서 가장 중요한 규칙은 하나다.

- 여러 체인이 동시에 매칭되더라도 첫 번째 체인 하나만 실행된다.

<br />

---

## 구성 요소

| 요소 | 역할 | 읽을 때 잡을 포인트 |
| --- | --- | --- |
| Servlet Container Filter Chain | 웹 요청이 가장 먼저 지나는 필터 구간 | 인코딩, 로깅, CORS 같은 일반 필터도 여기 포함 |
| DelegatingFilterProxy | 컨테이너와 Spring Bean 연결 | 직접 인증하지 않고 `springSecurityFilterChain`으로 위임 |
| FilterChainProxy | Spring Security 실제 진입점 | 체인 선택, 필터 실행, `SecurityContext` 정리 담당 |
| SecurityFilterChain | 요청별 보안 정책 묶음 | URL, 헤더, 요청 조건에 따라 다른 체인을 적용 |
| Security Filters | 인증과 인가를 실제 수행 | 순서에 따라 의미가 달라짐 |

이 구조를 먼저 봐야 하는 이유도 단순하다.

- 컨트롤러까지 가지도 않았는데 `401`이나 `403`이 떨어진다.
- CORS 프리플라이트가 막힌다.
- JWT 필터가 두 번 실행된다.
- `/api/**`와 `/admin/**`를 나눴는데 다른 체인이 적용된다.

이 문제들은 대부분 이 구조 안에서 설명된다.

<br />

---

## 요청이 지나가는 순서

1. **컨테이너 필터 체인 진입**  
   요청은 톰캣 같은 서블릿 컨테이너가 관리하는 필터들을 먼저 지난다.  
   이 구간에서 인코딩, 로깅, CORS 같은 일반 필터가 먼저 실행될 수 있다.

2. **`DelegatingFilterProxy` 진입**  
   이 필터는 요청을 Spring Security 쪽으로 넘긴다.  
   여기서는 보안 판단보다 "연결"이 핵심이다.

3. **`FilterChainProxy`가 체인 선택**  
   현재 요청에 맞는 `SecurityFilterChain`을 고른다.  
   체인이 여러 개라면 등록 순서와 매처 조건이 결과를 결정한다.

4. **선택된 체인의 보안 필터 실행**  
   여기서 인증 객체를 만들고, 익명 사용자를 처리하고, 최종 인가 판단을 한다.

5. **컨트롤러 도달과 정리**  
   필터 체인을 통과하면 요청은 `DispatcherServlet`과 컨트롤러로 넘어간다.  
   응답이 끝나는 시점에는 `SecurityContext` 정리도 같이 끝난다.

<br />

---

## 체인이 여러 개일 때

실무에서는 보안 정책이 하나로 끝나지 않는 경우가 많다.

- API는 토큰 기반
- 관리자 페이지는 세션 기반
- 공개 페이지는 인증 없이 허용

이런 분기를 보통 여러 `SecurityFilterChain`으로 나눈다.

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

위 설정이면 `/api/orders` 요청은 `apiChain`으로 들어가고, 나머지 요청은 `webChain`으로 들어간다.

여기서 자주 헷갈리는 포인트는 이 두 가지다.

| 증상 | 먼저 볼 것 |
| --- | --- |
| `/api/**` 요청이 다른 체인으로 간다 | `@Order` 순서 |
| 더 구체적인 체인이 먹히지 않는다 | 넓은 매처가 앞에 있는지 |

<br />

---

## 커스텀 필터를 넣을 때 보는 기준

`addFilterBefore`, `addFilterAfter`는 외워서 쓰는 API라기보다 시점을 정하는 API에 가깝다.

아래 질문 세 개로 먼저 나눠 보는 편이 낫다.

| 질문 | 의미 | 보통의 판단 |
| --- | --- | --- |
| 이 필터가 인증을 새로 만드는가 | 토큰을 읽어 인증 객체를 만드는지 | 인가 판단보다 앞에 둔다 |
| 이 필터가 이미 만들어진 인증을 읽는가 | 현재 사용자나 익명 사용자 여부를 읽는지 | 인증이 어느 정도 정리된 뒤에 둔다 |
| 실패를 어떤 응답으로 바꿔야 하는가 | `401`, `403`, 리다이렉트 중 무엇으로 연결되는지 | `ExceptionTranslationFilter`와 관계를 같이 본다 |

그리고 필터를 Spring Bean으로 만들었다면 컨테이너에 중복 등록되지 않게 막는 설정도 같이 봐야 한다.

```java
@Bean
FilterRegistrationBean<CustomFilter> customFilterRegistration(CustomFilter filter) {
    FilterRegistrationBean<CustomFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

이 설정이 없으면 같은 필터가 컨테이너 체인과 Security 체인에 모두 들어가 중복 실행될 수 있다.

<br />

---

## 자주 막히는 지점

| 문제 | 같이 봐야 하는 것 |
| --- | --- |
| CORS 설정을 넣었는데 프리플라이트가 막힌다 | 컨테이너 필터와 Security 필터의 순서 |
| 컨트롤러까지 가지도 않았는데 `401`, `403`이 떨어진다 | 예외가 어느 필터에서 처리됐는지 |
| `/api/**`와 `/admin/**`를 나눴는데 다른 체인이 적용된다 | 체인 매칭 순서와 매처 조건 |
| 커스텀 필터가 기대보다 이르거나 늦게 실행된다 | 인증 전/후 중 어느 시점이 필요한지 |
| 같은 필터가 두 번 실행된다 | 컨테이너 중복 등록 여부 |

설정 한 줄만 보고는 잘 안 풀리는 이유가 여기 있다.

어느 체인에 들어갔는지, 인증이 이미 만들어졌는지, 예외가 어느 필터에서 번역됐는지를 같이 봐야 한다.

<br />

---

## 디버깅 체크리스트

1. 현재 요청이 어느 `SecurityFilterChain`에 매칭됐는지 본다.
2. 실제 필터 목록이 어떤 순서로 구성됐는지 본다.
3. 인증 객체가 언제 생기고 언제 비어 있는지 본다.
4. 예외가 어디서 발생했고 누가 `401` 또는 `403`으로 바꿨는지 본다.

실제로 자주 보는 확인 포인트:

- `logging.level.org.springframework.security=DEBUG`
- `FilterChainProxy#getFilterChains()`
- `SecurityContextHolder` 상태 로그
- 요청 경로별 체인 매칭 결과

<br />

---

## 메모

이 문서에서 먼저 잡아야 할 것은 세부 필터 이름보다 구조다.

요청이 `DelegatingFilterProxy`를 거쳐 `FilterChainProxy`로 들어가고, 그 안에서 하나의 `SecurityFilterChain`이 선택된다는 흐름만 잡혀도 이후 인증 아키텍처, 예외 처리, CORS, 커스텀 필터 문서를 훨씬 수월하게 읽을 수 있다.
