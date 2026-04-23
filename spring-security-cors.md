Spring Security에서 CORS 문제를 이해할 때 가장 먼저 봐야 하는 것은 브라우저 보안 정책보다 필터 체인 안의 처리 순서입니다.

서버가 CORS를 허용하더라도 Preflight 요청이 보안 필터에서 먼저 막히면 브라우저는 이를 단순한 인증 실패가 아니라 CORS 실패로 보게 됩니다. 그래서 CORS는 단순 헤더 설정 문제가 아니라, 요청이 어느 단계에서 처리되는지까지 함께 봐야 하는 주제입니다.

<br />

---

## 한눈에 보기

먼저 아래 네 가지를 기준으로 보면 CORS 구조를 빠르게 잡을 수 있습니다.

- CORS는 브라우저가 다른 출처 요청을 검증하는 절차입니다.
- Preflight 요청은 실제 요청 전에 `OPTIONS`로 먼저 전송됩니다.
- Spring Security는 CORS를 보안 필터 체인 앞쪽에서 처리해야 합니다.
- `http.cors()`와 `CorsConfigurationSource`가 보통 가장 안정적인 설정 조합입니다.

요청 흐름은 아래와 같습니다.

```text
브라우저
-> OPTIONS Preflight 요청
-> Cors 처리
-> 허용 여부 판단
-> 실제 요청
-> 보안 필터 / 컨트롤러
```

<br />

---

## 소개

CORS는 다른 출처의 웹 애플리케이션이 현재 서버에 요청할 수 있는지를 브라우저가 확인하는 절차입니다.

중요한 점은 CORS가 서버 내부 보안 모듈이 아니라 브라우저 검증 규칙이라는 점입니다. 브라우저는 응답 헤더를 보고 요청 허용 여부를 판단하며, 특히 `OPTIONS` Preflight 요청에서 필요한 헤더를 받지 못하면 실제 요청 자체를 보내지 않습니다.

이 문서는 Spring Security 환경에서 CORS가 왜 필터 체인 순서 문제와 연결되는지, `http.cors()`가 어떤 역할을 하는지, `CorsConfigurationSource`와 다중 체인 구성이 실제 요청에 어떤 영향을 주는지를 구조 중심으로 정리합니다.

<br />

---

## CORS 요청 처리 경로

1. **브라우저가 출처를 확인합니다**  
   프론트엔드와 API 서버의 프로토콜, 호스트, 포트 중 하나라도 다르면 다른 출처 요청으로 봅니다.

2. **브라우저가 Preflight 필요 여부를 판단합니다**  
   `Authorization` 헤더, `application/json`, `PUT`, `DELETE` 같은 조건이 있으면 보통 `OPTIONS` Preflight 요청이 먼저 전송됩니다.

3. **서버가 CORS 정책으로 응답합니다**  
   허용된 Origin, 메서드, 헤더, 자격 증명 허용 여부를 응답 헤더에 담아야 합니다.

4. **브라우저가 응답 헤더를 검증합니다**  
   필요한 `Access-Control-*` 헤더가 없거나 값이 맞지 않으면 실제 요청은 차단됩니다.

5. **실제 요청이 보안 필터 체인으로 들어갑니다**  
   Preflight가 통과되어야 비로소 본 요청이 인증과 인가 흐름까지 들어갑니다.

<br />

---

## Spring Security와의 통합

Spring Security는 CORS를 가능한 한 필터 체인 앞쪽에서 처리해야 합니다.

공식 레퍼런스가 강조하는 핵심은 이것입니다.

- Preflight 요청에는 일반적으로 쿠키가 없습니다.
- Preflight가 인증보다 먼저 처리되지 않으면 Spring Security는 사용자를 미인증 상태로 보고 거부할 수 있습니다.
- 그 결과 브라우저는 보안 실패가 아니라 CORS 실패처럼 보이는 증상을 내게 됩니다.

보통 가장 안정적인 구성은 아래와 같습니다.

```java
http
    .cors(cors -> cors.configurationSource(corsConfigurationSource()))
    .authorizeHttpRequests(auth -> auth
        .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()
        .anyRequest().authenticated()
    );
```

그리고 CORS 정책은 `CorsConfigurationSource`로 명시합니다.

```java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration configuration = new CorsConfiguration();
    configuration.setAllowedOrigins(List.of("https://app.example.com"));
    configuration.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    configuration.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    configuration.setAllowCredentials(true);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", configuration);
    return source;
}
```

<br />

---

## securityMatcher와 다중 체인에서의 주의점

Spring Security를 여러 `SecurityFilterChain`으로 나눠 쓰는 경우 CORS도 체인 범위 안에서 같이 생각해야 합니다.

예를 들어 `/api/**` 전용 체인에만 CORS를 켜고, 나머지 체인에는 CORS를 빼두었다면 요청 경로에 따라 동작이 달라질 수 있습니다.

이 구간에서 특히 주의할 점은 아래와 같습니다.

- `securityMatcher`는 체인의 적용 범위를 좁힙니다.
- 특정 체인에만 CORS 정책이 있고 요청이 다른 체인으로 들어가면 기대한 헤더가 붙지 않을 수 있습니다.
- 여러 체인을 둘 때는 “어느 체인이 Preflight를 받는가”를 먼저 확인하는 편이 안전합니다.

즉, CORS는 단순히 전역 설정으로 끝나는 문제가 아니라, 실제로 어떤 `SecurityFilterChain`이 선택되는지와 함께 봐야 합니다.

<br />

---

## 설정 방식 선택

Spring 환경에는 CORS를 설정하는 경로가 여러 개 있습니다.

| 방식 | 특징 | 권장 상황 |
| --- | --- | --- |
| `@CrossOrigin` | 컨트롤러 단위로 빠르게 설정할 수 있습니다 | 작은 예제나 특정 엔드포인트 예외 처리 |
| `WebMvcConfigurer#addCorsMappings` | MVC 레벨에서 중앙 관리할 수 있습니다 | Spring MVC 중심 애플리케이션 |
| `http.cors()` + `CorsConfigurationSource` | 보안 정책과 함께 중앙 관리할 수 있습니다 | Spring Security를 쓰는 대부분의 경우 |

실무에서는 보통 `http.cors()`와 `CorsConfigurationSource` 조합을 우선으로 보고, `@CrossOrigin`은 예외적인 경우에만 제한적으로 쓰는 편이 읽기 쉽고 충돌 가능성도 낮습니다.

<br />

---

## 자주 발생하는 문제

| 문제 | 함께 확인할 항목 |
| --- | --- |
| CORS 설정을 했는데도 브라우저가 CORS 에러를 냅니다 | `http.cors()`가 실제로 활성화되어 있는지 |
| Preflight가 401 또는 403으로 막힙니다 | `OPTIONS` 요청이 인증 전에 허용되는지 |
| 특정 경로만 CORS가 실패합니다 | 요청이 어떤 `SecurityFilterChain`으로 들어가는지 |
| 쿠키 기반 인증과 함께 쓰는데 브라우저가 거부합니다 | `AllowCredentials`와 `AllowedOrigins` 조합이 올바른지 |
| 설정은 맞아 보이는데 헤더가 붙지 않습니다 | 실제 응답이 CORS 정책을 적용한 체인에서 만들어졌는지 |

설정 한 줄만 보고는 원인을 찾기 어려운 이유도 여기에 있습니다.

Preflight 요청이 실제로 서버까지 도달했는지, 어떤 체인이 그 요청을 받았는지, 응답 헤더가 어떤 시점에 붙었는지를 함께 봐야 합니다.

<br />

---

## 점검 방법

1. 브라우저 개발자 도구에서 `OPTIONS` Preflight 요청이 실제로 전송되는지 확인합니다.
2. Preflight 응답에 `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`가 있는지 확인합니다.
3. `http.cors()`와 `CorsConfigurationSource`가 실제로 연결되어 있는지 확인합니다.
4. 다중 체인이라면 현재 요청이 어떤 `SecurityFilterChain`에 매칭되는지 확인합니다.
5. `OPTIONS` 요청이 인증이나 CSRF에 의해 먼저 막히고 있지 않은지 확인합니다.

실제로 자주 보는 확인 포인트는 아래와 같습니다.

- `logging.level.org.springframework.security=DEBUG`
- 브라우저 Network 탭의 `OPTIONS` 요청
- 요청 경로별 체인 매칭 결과
- 현재 응답의 `Access-Control-*` 헤더 값

<br />

---

## 정리

이 문서에서 먼저 잡아야 할 것은 CORS 헤더 이름보다 처리 순서입니다.

브라우저가 Preflight로 먼저 확인하고, Spring Security는 이 요청을 인증보다 앞에서 처리해야 하며, 실제 요청이 어떤 `SecurityFilterChain`으로 들어가는지에 따라 결과가 달라질 수 있다는 흐름만 분명해져도 CORS 문제를 훨씬 구조적으로 볼 수 있습니다.

여기에 더해 `http.cors()`와 `CorsConfigurationSource`의 연결, `securityMatcher`에 따른 체인 범위, `AllowCredentials`와 허용 Origin의 관계까지 같이 이해하면 Spring Security 환경에서 CORS를 더 안정적으로 운영할 수 있습니다.
