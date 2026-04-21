# Spring Security Servlet 아키텍처

Spring Security를 처음 읽을 때 가장 먼저 걸리는 부분은 설정 문법보다 구조다.  
요청이 어디서 들어와서, 누가 체인을 고르고, 어떤 필터들이 어떤 순서로 실행되는지 감이 잡히지 않으면 `401`, `403`, 리다이렉트, CORS 문제도 전부 따로 노는 것처럼 보인다.

이 문서는 Servlet 환경에서 Spring Security가 요청을 어떻게 처리하는지 먼저 잡아두는 용도로 쓴다.  
핵심은 세 가지다.

- 컨테이너 필터와 Spring Security 필터는 같은 것이 아니다.
- Spring Security는 필터 하나가 아니라 `요청별로 다른 체인`을 고르는 구조다.
- 커스텀 필터 문제는 대부분 "어느 시점에 끼워야 하는가" 문제로 돌아온다.

## 전체 흐름

```mermaid
flowchart TD
    client["클라이언트 요청"]:::primary
    container["Servlet Container <br /> Filter Chain"]:::primary
    proxy["DelegatingFilterProxy"]:::accent
    chainProxy["FilterChainProxy"]:::accent
    chain["SecurityFilterChain 선택"]:::accent
    filters["보안 필터 실행"]:::primary
    app["DispatcherServlet <br /> Controller"]:::primary
    note["여러 체인이 매칭돼도 <br /> 첫 번째 체인만 실행"]:::note

    client --> container --> proxy --> chainProxy --> chain --> filters --> app
    note -.-> chain

    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2
```

한 줄로 줄이면 이렇게 볼 수 있다.

요청은 먼저 서블릿 컨테이너 필터 체인을 지나고, 그 안에서 `DelegatingFilterProxy`를 만나 Spring Security 쪽으로 들어간다.  
그 다음 실제 진입점인 `FilterChainProxy`가 현재 요청에 맞는 `SecurityFilterChain` 하나를 고르고, 그 체인 안의 보안 필터들이 순서대로 실행된다.

## 왜 이 구조를 먼저 봐야 하는가

실제로 자주 막히는 문제는 대부분 여기서 출발한다.

- CORS 설정을 넣었는데도 프리플라이트 요청이 막힌다.
- 컨트롤러까지 가지도 않았는데 `401`이나 `403`이 떨어진다.
- JWT 필터를 추가했는데 두 번 실행되거나, 아예 기대한 시점에 돌지 않는다.
- `/api/**`와 `/admin/**`를 나눴는데 다른 체인이 적용된다.

이런 문제는 설정 한 줄만 보고는 잘 안 풀린다.  
요청이 어떤 체인에 들어갔는지, 인증이 이미 만들어진 뒤인지, 예외가 어느 필터에서 번역되는지를 같이 봐야 한다.

## 구성요소

### Servlet Container Filter Chain

브라우저 요청이 가장 먼저 지나는 구간이다.  
여기에는 Spring Security 말고도 인코딩, 로깅, 압축, CORS 같은 일반 필터가 함께 들어간다.

즉, Spring Security는 웹 요청 전체를 단독으로 받는 구조가 아니라, 컨테이너 필터 체인 안의 한 지점에서 연결된다.

### DelegatingFilterProxy

컨테이너 필터와 Spring Bean을 연결하는 다리다.  
이 필터가 직접 인증이나 인가를 처리하는 것은 아니다.

역할은 단순하다.

- 컨테이너 레벨에서 요청을 받는다.
- `springSecurityFilterChain`이라는 이름의 Spring Bean을 찾는다.
- 실제 처리는 그 Bean에게 위임한다.

따라서 이 단계는 "보안 판단"보다 "연결"에 가깝다.

### FilterChainProxy

Spring Security의 실제 진입점이다.  
여기서부터는 진짜 보안 처리라고 보면 된다.

이 객체가 하는 일은 크게 세 가지다.

- 현재 요청에 맞는 `SecurityFilterChain`을 찾는다.
- 그 체인 안의 필터를 순서대로 실행한다.
- 요청이 끝난 뒤 `SecurityContext` 정리까지 맡는다.

Spring Security를 구조적으로 이해한다는 말은 결국 이 `FilterChainProxy`가 체인을 어떻게 고르는지 이해한다는 뜻에 가깝다.

### SecurityFilterChain

요청 조건별 보안 정책 묶음이다.  
보통 URL 패턴으로 나누지만, 헤더나 다른 조건으로도 나눌 수 있다.

예를 들면 이런 식이다.

- `/api/**`는 세션 없이 토큰 기반 인증
- `/admin/**`는 세션과 폼 로그인 사용
- `/public/**`는 인증 없이 허용

중요한 점은 Spring Security가 요청마다 "필터를 새로 조립"하는 것이 아니라, 미리 준비된 체인 중 하나를 선택한다는 점이다.

### Security Filters

여기서 실제 인증과 인가가 처리된다.  
대표적으로 이런 필터들이 들어간다.

- `SecurityContextHolderFilter`
- `UsernamePasswordAuthenticationFilter`
- `AnonymousAuthenticationFilter`
- `ExceptionTranslationFilter`
- `AuthorizationFilter`

필터 이름을 외우는 것보다 중요한 것은 순서다.  
같은 필터라도 앞에 놓이느냐 뒤에 놓이느냐에 따라 의미가 달라진다.

## 요청이 지나가는 순서

### 1. 컨테이너 필터 체인 진입

요청은 먼저 톰캣 같은 서블릿 컨테이너가 관리하는 필터들을 지난다.  
이 구간에서 CORS, 인코딩, 로깅 같은 일반 필터가 먼저 실행될 수 있다.

### 2. DelegatingFilterProxy 진입

컨테이너 체인 안에서 `DelegatingFilterProxy`를 만나면 요청이 Spring Security 쪽으로 넘어간다.  
이 시점부터는 보안 관련 처리가 Spring Bean 기반으로 진행된다.

### 3. FilterChainProxy가 체인 선택

`FilterChainProxy`는 현재 요청 경로와 조건을 보고, 등록된 `SecurityFilterChain`들 중 하나를 고른다.

여기서 중요한 규칙은 하나다.

- 여러 체인이 매칭되더라도 첫 번째 체인 하나만 실행된다.

그래서 더 구체적인 매처가 앞에 오고, 넓은 매처가 뒤에 와야 한다.

### 4. 선택된 체인의 보안 필터 실행

체인이 정해지면 그 안의 필터들이 순서대로 실행된다.  
보통 흐름은 다음 질문을 따라간다.

- 현재 요청에 인증 정보가 있는가
- 인증 정보를 꺼내거나 새로 만들 수 있는가
- 익명 사용자로 처리할 것인가
- 이 요청을 허용할 것인가
- 예외가 나면 `401` 또는 `403`으로 어떻게 바꿀 것인가

### 5. 컨트롤러 도달과 정리

필터 체인을 무사히 통과하면 요청은 `DispatcherServlet`과 컨트롤러로 넘어간다.  
응답이 나가는 시점에는 `SecurityContext` 정리까지 함께 끝난다.

## 체인이 여러 개일 때

실무에서는 보통 보안 정책이 하나로 끝나지 않는다.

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

위 설정이면 `/api/orders` 요청은 `apiChain`으로 들어가고, 그 외 요청은 `webChain`으로 들어간다.  
여기서 `/**`가 더 넓은 범위이기 때문에 보통 뒤에 둔다.

체인 분기에서 문제가 생기면 대부분 아래 둘 중 하나다.

- `@Order`가 기대와 다르다.
- 넓은 매처가 먼저 잡아먹고 있다.

## 커스텀 필터를 넣을 때 보는 기준

`addFilterBefore`, `addFilterAfter`는 외워서 쓰는 API가 아니라 기준을 정하고 써야 하는 API다.  
먼저 아래 질문부터 보는 편이 낫다.

### 이 필터가 인증을 만들어내는가

토큰을 읽고 인증 객체를 만드는 필터라면, 인가 판단 전에 실행되어야 한다.  
즉, 권한 검사보다 앞에 있어야 의미가 있다.

### 이 필터가 이미 만들어진 인증을 읽는가

현재 로그인한 사용자나 익명 사용자 여부를 읽어야 하는 필터라면, 인증이 어느 정도 정리된 뒤에 두는 편이 맞다.

### 실패를 어떤 응답으로 바꿔야 하는가

예외가 났을 때 `401`, `403`, 리다이렉트 중 무엇으로 연결되어야 하는지에 따라 기준 필터가 달라진다.  
예외 처리를 Spring Security 흐름 안에서 받고 싶다면 `ExceptionTranslationFilter`와의 관계를 같이 봐야 한다.

필터를 Spring Bean으로 만들었다면 컨테이너에 중복 등록되지 않게 막아두는 것도 중요하다.

```java
@Bean
FilterRegistrationBean<CustomFilter> customFilterRegistration(CustomFilter filter) {
    FilterRegistrationBean<CustomFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

이 설정이 없으면 같은 필터가 컨테이너 체인과 Security 체인에 모두 들어가 중복 실행될 수 있다.

## 디버깅할 때 먼저 보는 것

처음부터 모든 필터를 깊게 파기보다, 보통 아래 순서로 보면 문제를 빨리 잡는다.

1. 현재 요청이 어느 `SecurityFilterChain`에 매칭됐는지 확인
2. 실제 필터 목록이 어떤 순서로 구성됐는지 확인
3. 인증 객체가 언제 생기고 언제 비어 있는지 확인
4. 예외가 어디서 발생했고 누가 `401` 또는 `403`으로 바꿨는지 확인

실제로 도움이 되는 확인 포인트:

- `logging.level.org.springframework.security=DEBUG`
- `FilterChainProxy#getFilterChains()`
- `SecurityContextHolder` 상태 로그
- 요청 경로별 체인 매칭 결과

## 같이 보면 좋은 주제

- Spring Security 인증 아키텍처
- Spring Security Filter Chain 예외 처리
- Spring Security CORS
- Spring Security 커스텀 필터 설계

## 메모

이 문서에서 먼저 잡아야 할 것은 세부 필터 이름이 아니라 구조다.  
요청이 `DelegatingFilterProxy`를 거쳐 `FilterChainProxy`로 들어가고, 그 안에서 하나의 `SecurityFilterChain`이 선택된다는 흐름만 잡혀도 이후 문서들이 훨씬 읽기 쉬워진다.
