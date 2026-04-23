Spring Security에서 예외 처리를 이해할 때 가장 먼저 구분해야 할 것은 예외가 발생한 레이어입니다.

컨트롤러와 서비스에서 발생한 예외는 MVC 예외 처리로 다루지만, 인증과 인가 과정에서 발생한 예외는 컨트롤러에 도달하기 전에 Spring Security 필터 체인에서 처리됩니다. 이 경계를 분명하게 보면 `401`, `403`, 로그인 페이지 리다이렉트, API JSON 에러 응답이 같은 흐름 안에서 정리됩니다.

<br />

---

## 한눈에 보기

먼저 아래 네 가지를 기준으로 보면 예외 처리 구조를 빠르게 잡을 수 있습니다.

- Spring Security 예외는 대체로 필터 체인에서 처리됩니다.
- `ExceptionTranslationFilter`는 보안 예외를 HTTP 응답으로 바꾸는 번역기 역할을 합니다.
- 미인증 상태는 `AuthenticationEntryPoint`가 처리합니다.
- 인증은 되었지만 권한이 부족한 상태는 `AccessDeniedHandler`가 처리합니다.

예외 흐름은 아래와 같습니다.

```text
요청
-> Spring Security Filter Chain
-> AuthenticationException / AccessDeniedException 발생
-> ExceptionTranslationFilter
-> AuthenticationEntryPoint 또는 AccessDeniedHandler
-> 401 / 403 / Redirect 응답
```

<br />

---

## 소개

Spring Security 예외는 일반 MVC 예외와 처리 위치가 다릅니다.

`AuthenticationException`과 `AccessDeniedException`은 대부분 필터 체인 아래쪽에서 발생하고, `ExceptionTranslationFilter`가 이를 받아 HTTP 응답으로 번역합니다. 이 구조가 분명하지 않으면 REST API에서 왜 HTML 로그인 페이지가 응답으로 내려오는지, 왜 `@ControllerAdvice`가 아무 역할을 하지 않는지, 왜 같은 `AccessDeniedException`이 상황에 따라 `401` 또는 `403`으로 보이는지 설명하기 어려워집니다.

이 문서는 보안 예외가 필터 체인에서 어떻게 처리되는지, `AuthenticationEntryPoint`, `AccessDeniedHandler`, `RequestCache`가 각각 어떤 역할을 맡는지, 그리고 API와 화면 요청에서 예외 응답 전략을 어떻게 나누어야 하는지를 구조 중심으로 정리합니다.

<br />

---

## 핵심 구성 요소

| 구성 요소 | 역할 | 확인할 점 |
| --- | --- | --- |
| ExceptionTranslationFilter | 보안 예외를 HTTP 응답으로 번역합니다 | 모든 예외를 처리하지는 않습니다 |
| AuthenticationEntryPoint | 미인증 상태의 접근 실패를 처리합니다 | 로그인 페이지 리다이렉트 또는 401 JSON 응답으로 연결됩니다 |
| AccessDeniedHandler | 인증된 사용자의 권한 부족을 처리합니다 | 보통 403 응답을 만듭니다 |
| RequestCache | 원래 요청을 저장합니다 | 폼 로그인에서 로그인 후 원래 페이지 복귀에 사용됩니다 |
| AuthenticationTrustResolver | 현재 사용자가 익명인지 판단합니다 | 같은 예외도 401/403 분기를 바꿀 수 있습니다 |

이 구조를 먼저 보는 이유도 명확합니다.

- REST API에서 인증 실패 시 HTML 로그인 페이지가 내려옵니다.
- 권한 부족인데 기대한 것과 다른 상태 코드가 내려옵니다.
- `@ControllerAdvice`가 인증/인가 예외를 전혀 잡지 못합니다.
- 일반 예외 처리 필터가 401/403 흐름까지 깨뜨립니다.

위 문제들은 대부분 이 구조 안에서 설명됩니다.

<br />

---

## 예외 처리 경로

1. **보안 필터 아래에서 예외가 발생합니다**  
   인증 실패라면 `AuthenticationException`, 인가 실패라면 `AccessDeniedException`이 올라옵니다.

2. **`ExceptionTranslationFilter`가 예외를 가로챕니다**  
   이 필터는 보안 예외 전용 번역기입니다. `NullPointerException`이나 `IllegalStateException` 같은 일반 예외까지 책임지지는 않습니다.

3. **예외 종류와 현재 인증 상태를 확인합니다**  
   `AuthenticationException`은 바로 인증 실패로 보고 처리합니다. `AccessDeniedException`은 현재 사용자가 익명인지, 이미 인증된 상태인지를 함께 확인합니다.

4. **미인증 상태면 `AuthenticationEntryPoint`를 호출합니다**  
   웹 애플리케이션이라면 로그인 페이지 리다이렉트, REST API라면 401 JSON 응답 같은 전략이 여기서 결정됩니다.

5. **인증된 사용자라면 `AccessDeniedHandler`를 호출합니다**  
   이 단계에서는 보통 403 응답을 만듭니다.

<br />

---

## 401과 403이 갈리는 기준

실무에서 가장 자주 헷갈리는 부분은 같은 권한 문제처럼 보여도 결과가 `401` 또는 `403`으로 갈린다는 점입니다.

핵심 기준은 현재 사용자가 익명인지, 이미 인증된 상태인지입니다.

| 상황 | 예외 | 처리 결과 |
| --- | --- | --- |
| 미인증 사용자가 보호 자원에 접근합니다 | `AuthenticationException` 또는 익명 상태의 `AccessDeniedException` | `AuthenticationEntryPoint`가 처리합니다 |
| 인증된 사용자가 권한 없는 자원에 접근합니다 | `AccessDeniedException` | `AccessDeniedHandler`가 처리합니다 |

즉, 같은 `AccessDeniedException`이라도 현재 사용자가 익명인지 여부에 따라 실제 응답은 달라질 수 있습니다.

이 규칙을 이해하면 “권한 부족인데 왜 403이 아니라 로그인 페이지로 이동하지?” 같은 질문이 구조적으로 설명됩니다.

<br />

---

## API와 화면 요청의 전략 분리

폼 로그인 기반 화면 요청과 REST API 요청은 예외 처리 전략이 다를 수밖에 없습니다.

- 화면 요청은 로그인 페이지 리다이렉트가 자연스럽습니다.
- API 요청은 일관된 상태 코드와 JSON 응답이 더 중요합니다.

그래서 보통은 체인을 분리하거나, 같은 체인 안에서도 엔드포인트 성격에 맞게 `AuthenticationEntryPoint`와 `AccessDeniedHandler`를 다르게 둡니다.

```java
http
    .exceptionHandling(ex -> ex
        .authenticationEntryPoint(jsonAuthenticationEntryPoint)
        .accessDeniedHandler(jsonAccessDeniedHandler)
    );
```

폼 로그인 환경에서 원래 요청으로 되돌아가야 한다면 `RequestCache`가 함께 동작합니다. 반대로 REST API에서는 `NullRequestCache`로 단순화하는 편이 더 자연스러운 경우가 많습니다.

<br />

---

## 일반 예외와의 경계

`ExceptionTranslationFilter`는 보안 예외 전용이라는 점을 반드시 기억해야 합니다.

- `AuthenticationException`
- `AccessDeniedException`

이 두 예외만 대상입니다.

반대로 아래와 같은 예외는 직접 처리 대상이 아닙니다.

- `NullPointerException`
- `IllegalArgumentException`
- `JwtException`을 감싸지 않은 일반 런타임 예외

그래서 필터 체인에서 일반 예외를 JSON으로 통일하고 싶다면 별도 예외 처리 필터를 두되, 보안 예외는 다시 던져 `ExceptionTranslationFilter`가 처리하게 하는 편이 안전합니다.

<br />

---

## 자주 발생하는 문제

| 문제 | 함께 확인할 항목 |
| --- | --- |
| API에서 로그인 페이지 HTML이 내려옵니다 | `AuthenticationEntryPoint`가 웹용으로 설정된 것은 아닌지 |
| 권한 부족인데 401처럼 보입니다 | 현재 사용자가 실제로 익명 상태인지 |
| `@ControllerAdvice`가 보안 예외를 잡지 못합니다 | 예외가 필터 체인에서 끝난 것은 아닌지 |
| 모든 예외를 500 JSON으로 바꿨더니 인증 흐름이 깨집니다 | 보안 예외까지 필터에서 삼키고 있지 않은지 |
| 로그인 후 원래 페이지 복귀가 어색합니다 | `RequestCache` 전략이 맞는지 |

설정 한 줄만 보고는 문제를 풀기 어려운 이유도 여기에 있습니다.

예외 종류, 현재 인증 상태, 예외를 번역하는 컴포넌트, 요청 종류(API/화면)를 함께 봐야 합니다.

<br />

---

## 점검 방법

1. 현재 예외가 필터 체인 안에서 발생했는지 확인합니다.
2. 예외 타입이 `AuthenticationException`인지 `AccessDeniedException`인지 확인합니다.
3. 현재 사용자가 익명인지, 이미 인증된 상태인지 확인합니다.
4. 어떤 `AuthenticationEntryPoint` 또는 `AccessDeniedHandler`가 연결되어 있는지 확인합니다.
5. REST API라면 `RequestCache`가 불필요하게 동작하고 있지 않은지 확인합니다.

실제로 자주 보는 확인 포인트는 아래와 같습니다.

- `logging.level.org.springframework.security=DEBUG`
- `ExceptionTranslationFilter` 전후 로그
- 현재 `SecurityContextHolder`의 인증 상태
- API 체인과 화면 체인의 예외 처리 설정 차이

<br />

---

## 정리

이 문서에서 먼저 잡아야 할 것은 상태 코드 자체보다 예외가 처리되는 레이어입니다.

보안 예외는 대체로 컨트롤러 이전의 필터 체인에서 처리되고, `ExceptionTranslationFilter`가 이를 `AuthenticationEntryPoint` 또는 `AccessDeniedHandler`로 연결한다는 흐름만 분명해져도 `401`, `403`, 로그인 페이지 리다이렉트, API JSON 응답을 한 구조 안에서 이해할 수 있습니다.

여기에 더해 익명 사용자와 인증된 사용자의 분기, `RequestCache`의 역할, 일반 예외와 보안 예외의 경계를 같이 이해하면 REST API와 화면 요청 모두에서 일관된 예외 처리 전략을 설계하기 쉬워집니다.
