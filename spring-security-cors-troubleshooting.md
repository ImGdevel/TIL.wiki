Spring Security 환경에서 CORS 에러는 설정이 아예 없어서만 생기지 않습니다. 오히려 설정은 있어 보이는데도 브라우저가 막는 경우가 더 많고, 이때는 대부분 필터 체인 순서와 실제 요청 경로를 따라가야 원인이 보입니다.

<br />

---

## 한눈에 보기

| 증상 | 먼저 볼 항목 | 자주 나오는 원인 |
| --- | --- | --- |
| 브라우저에만 CORS 에러가 보임 | `OPTIONS` Preflight 응답 | 응답 헤더 누락 또는 잘못된 값 |
| 서버 로그에는 401/403이 찍힘 | 어떤 필터가 막았는지 | Preflight가 인증 전에 거부됨 |
| 일부 경로만 실패함 | 어떤 `SecurityFilterChain`이 선택됐는지 | 체인별 CORS 범위가 다름 |
| 쿠키 기반 요청만 실패함 | `AllowCredentials`와 Origin 조합 | `*`와 자격 증명 설정 충돌 |

<br />

---

## 소개

CORS 문제는 브라우저가 서버 응답 헤더를 보고 차단하는 현상입니다. 그래서 서버 입장에서는 단순 401이나 403처럼 보일 수 있지만, 브라우저는 이를 CORS 실패로 표시할 수 있습니다.

Spring Security를 쓰는 경우에는 특히 Preflight 요청이 어느 필터에서 처리되는지, 그리고 어떤 체인이 그 요청을 받는지가 중요합니다. 이 문서는 “왜 안 되는가”를 증상 기반으로 추적하는 흐름을 중심으로 정리합니다.

<br />

---

## 가장 먼저 볼 흐름

CORS 문제를 추적할 때는 아래 순서로 보면 됩니다.

1. 브라우저가 `OPTIONS` Preflight 요청을 실제로 보냈는지 확인합니다.
2. 서버가 그 요청에 어떤 상태 코드로 응답했는지 확인합니다.
3. 응답에 필요한 `Access-Control-*` 헤더가 있는지 확인합니다.
4. 그 요청이 어떤 `SecurityFilterChain`으로 들어갔는지 확인합니다.
5. 인증, CSRF, 인가 중 어디서 막혔는지 구분합니다.

이 순서를 거치면 대부분의 CORS 문제는 구조적으로 분해됩니다.

<br />

---

## 증상별로 보는 원인

### 1. 브라우저에는 CORS 에러, 서버에는 401

이 경우 가장 흔한 원인은 Preflight 요청이 인증 전에 막힌 것입니다.

- `http.cors()`가 빠져 있습니다
- `OPTIONS` 요청이 인증 대상에 포함돼 있습니다
- 체인 앞쪽에서 CORS 헤더가 붙기 전에 거부됩니다

### 2. 설정은 맞아 보이는데 일부 API만 실패

이 경우는 대개 다중 `SecurityFilterChain`을 의심합니다.

- `/api/**` 체인에는 CORS가 있습니다
- `/admin/**` 체인에는 CORS가 없습니다
- 실제 요청이 기대와 다른 체인으로 매칭됩니다

### 3. 프론트엔드 로컬에서는 되고 운영에서 실패

Origin 값이 다르거나, `AllowCredentials`와 허용 Origin 조합이 환경별로 달라진 경우가 많습니다.

<br />

---

## 실제로 많이 놓치는 지점

| 체크 포인트 | 설명 |
| --- | --- |
| `http.cors()` | Spring Security가 CORS 처리를 필터 체인 안에서 인식하게 합니다 |
| `CorsConfigurationSource` | 어떤 Origin, 메서드, 헤더를 허용할지 실제 정책을 제공합니다 |
| `OPTIONS` 허용 | Preflight를 인증보다 앞에서 통과시켜야 할 때가 많습니다 |
| 다중 체인 범위 | 요청이 어떤 체인으로 매칭되는지 먼저 봐야 합니다 |
| `AllowCredentials` | `true`인 경우 허용 Origin을 구체적으로 지정해야 합니다 |

예시는 보통 아래처럼 구성합니다.

```java
http
    .cors(cors -> cors.configurationSource(corsConfigurationSource()))
    .authorizeHttpRequests(auth -> auth
        .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()
        .anyRequest().authenticated()
    );
```

<br />

---

## 디버깅 순서

### 1. 브라우저 Network 탭 확인

`OPTIONS` 요청이 실제로 존재하는지 먼저 봅니다. 요청이 없다면 브라우저 단계가 아니라 프론트엔드 요청 구성 문제일 수 있습니다.

### 2. 상태 코드와 응답 헤더 확인

`Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`가 응답에 있는지 확인합니다.

### 3. Spring Security 디버그 로그 확인

```yaml
logging:
  level:
    org.springframework.security: DEBUG
```

이 로그를 켜면 어떤 필터와 체인이 요청을 받았는지 추적하기 쉬워집니다.

### 4. 체인 매칭 확인

다중 체인을 쓰는 경우 현재 요청이 어느 `SecurityFilterChain`으로 들어갔는지 반드시 확인합니다.

### 5. 인증/CSRF/인가 구분

Preflight가 CSRF에 걸리는지, 인증에 걸리는지, 인가에 걸리는지를 구분해야 해결책이 달라집니다.

<br />

---

## 자주 발생하는 문제

### 1. Web MVC에는 CORS 설정이 있는데 Security는 모름

`WebMvcConfigurer`나 `@CrossOrigin`만 믿고 `http.cors()`를 빼면 Security 체인이 기대대로 협력하지 않을 수 있습니다.

### 2. `AllowCredentials(true)`와 `allowedOrigins("*")`를 함께 사용

이 조합은 브라우저 정책과 충돌합니다. 자격 증명을 허용할 때는 Origin을 구체적으로 지정하는 편이 안전합니다.

### 3. 프록시나 게이트웨이에서 `OPTIONS`를 먼저 처리

애플리케이션이 아니라 앞단 인프라가 `OPTIONS`를 잘못 응답하면 서버 코드만 봐서는 원인이 안 보입니다.

### 4. 특정 경로만 CORS가 실패

대개 체인 매칭 범위나 경로별 정책 차이 문제입니다. 전역 설정 하나만 보고 있으면 원인을 놓치기 쉽습니다.

<br />

---

## 점검 질문

1. Preflight 요청이 실제로 서버까지 도달하는가
2. 응답 헤더가 브라우저가 기대하는 값과 정확히 일치하는가
3. 현재 요청은 어떤 `SecurityFilterChain`으로 들어가는가
4. `OPTIONS` 요청이 인증 또는 CSRF에 걸리고 있지는 않은가
5. 환경별 Origin과 자격 증명 설정이 서로 맞는가

<br />

---

## 정리

Spring Security에서 CORS 문제는 보통 “헤더 몇 개를 더 넣자”로 끝나지 않습니다.

- Preflight가 어디서 처리되는지
- 어떤 체인이 그 요청을 받는지
- 응답 헤더가 실제 브라우저 요구와 맞는지

이 세 가지를 같이 봐야 합니다.

즉, CORS를 고친다는 것은 설정 값을 외우는 일보다 요청 흐름을 따라 원인을 분리하는 일에 가깝습니다.
