Spring Security에서 인증이 어떻게 처리되는지는 설정 문법보다 흐름을 먼저 보는 편이 이해가 빠릅니다.

요청이 어느 필터에서 자격 증명을 읽고, 누가 인증을 위임하며, 어떤 컴포넌트가 실제 검증을 수행하고, 최종 결과가 어디에 저장되는지를 분명하게 보면 JSON 로그인, 세션 로그인, JWT, 커스텀 인증 확장이 같은 구조 안에서 정리됩니다.

<br />

---

## 한눈에 보기

먼저 아래 네 가지를 기준으로 보면 인증 구조를 빠르게 잡을 수 있습니다.

- 인증 필터는 자격 증명을 추출하고 인증을 위임합니다.
- `AuthenticationManager`는 적절한 `AuthenticationProvider`를 찾습니다.
- `AuthenticationProvider`가 실제 검증을 수행합니다.
- 성공한 인증 결과는 `SecurityContextHolder`에 저장됩니다.

인증 흐름은 아래와 같습니다.

```text
클라이언트 요청
-> AuthenticationFilter
-> AuthenticationManager
-> AuthenticationProvider
-> UserDetailsService / PasswordEncoder / Token Verifier
-> 인증된 Authentication
-> SecurityContextHolder
```

<br />

---

## 소개

Spring Security는 인증을 한 컴포넌트가 단독으로 처리하지 않습니다.

인증 필터, `AuthenticationManager`, `AuthenticationProvider`, 사용자 조회 컴포넌트, `SecurityContextHolder`가 역할을 나눠서 처리합니다. 이 구조를 이해하면 폼 로그인, JSON 로그인, JWT 인증처럼 입력 방식은 달라도 내부 판단 흐름은 공통된 틀 안에서 설명할 수 있습니다.

이 문서는 Servlet 기반 애플리케이션에서 인증 요청이 어떤 단계를 지나가는지, `ProviderManager`가 여러 `AuthenticationProvider`를 어떻게 조율하는지, 그리고 인증 성공 후 `SecurityContext`가 어떻게 저장되고 정리되는지를 구조 중심으로 정리합니다.

<br />

---

## 핵심 구성 요소

| 구성 요소 | 역할 | 확인할 점 |
| --- | --- | --- |
| AuthenticationFilter | 요청에서 자격 증명을 추출하고 인증을 위임합니다 | 직접 비밀번호를 검증하지는 않습니다 |
| AuthenticationManager | 인증 처리를 적절한 프로바이더에 위임합니다 | 보통 구현체는 `ProviderManager`입니다 |
| AuthenticationProvider | 실제 인증 로직을 수행합니다 | 토큰 타입별로 여러 개를 둘 수 있습니다 |
| UserDetailsService | 사용자 정보를 읽어옵니다 | 아이디 기반 조회 어댑터 역할을 맡습니다 |
| PasswordEncoder | 비밀번호를 비교하거나 인코딩합니다 | 평문 비교 대신 인코더를 사용합니다 |
| SecurityContextHolder | 현재 요청의 인증 정보를 보관합니다 | 기본적으로 `ThreadLocal` 기반입니다 |

이 구조를 먼저 봐야 하는 이유도 명확합니다.

- 로그인은 성공했는데 현재 사용자가 비어 있습니다.
- JSON 로그인 필터를 추가했는데 기존 로그인과 섞입니다.
- JWT와 세션 기반 인증을 함께 쓸 때 어느 프로바이더가 선택되는지 헷갈립니다.
- 인증은 성공했는데 자격 증명이나 권한 정보가 기대와 다릅니다.

위 문제들은 대부분 인증 구조 안에서 설명됩니다.

<br />

---

## 인증 처리 경로

1. **인증 필터가 자격 증명을 읽습니다**  
   폼 로그인이라면 `UsernamePasswordAuthenticationFilter`, JSON 로그인이라면 커스텀 인증 필터가 요청에서 사용자 이름과 비밀번호 같은 자격 증명을 읽습니다.

2. **미인증 `Authentication` 객체를 만듭니다**  
   이 시점의 토큰은 아직 검증되지 않았습니다. 보통 `UsernamePasswordAuthenticationToken.unauthenticated(...)` 같은 형태로 시작합니다.

3. **`AuthenticationManager`에 인증을 위임합니다**  
   필터는 직접 검증하지 않고 `authenticate(...)`를 호출합니다. 여기서부터는 인증 매니저와 프로바이더의 영역입니다.

4. **`ProviderManager`가 적절한 프로바이더를 찾습니다**  
   등록된 `AuthenticationProvider` 목록을 순회하면서 `supports(...)`로 현재 토큰 타입을 처리할 수 있는지 확인합니다.

5. **선택된 프로바이더가 실제 인증을 수행합니다**  
   아이디/비밀번호 기반이라면 `UserDetailsService`와 `PasswordEncoder`를 사용하고, JWT 기반이라면 토큰 서명과 클레임을 검증합니다.

6. **성공한 인증 결과를 반환합니다**  
   인증에 성공하면 권한이 채워진 `Authentication`이 반환됩니다. `ProviderManager`는 기본적으로 민감한 자격 증명을 지우도록 구성됩니다.

7. **인증 결과를 `SecurityContextHolder`에 저장합니다**  
   필터는 최종 인증 객체를 `SecurityContextHolder`에 넣습니다. 이후 컨트롤러, 서비스, 인가 필터는 이 값을 사용합니다.

<br />

---

## ProviderManager와 AuthenticationProvider

대부분의 애플리케이션에서 `AuthenticationManager` 구현체는 `ProviderManager`입니다.

이 구조가 중요한 이유는 하나의 애플리케이션에 여러 인증 방식을 동시에 붙일 수 있기 때문입니다.

- 폼 로그인은 `DaoAuthenticationProvider`가 처리합니다.
- JWT 인증은 커스텀 `AuthenticationProvider`가 처리할 수 있습니다.
- 소셜 로그인이나 외부 인증 서버도 별도 프로바이더로 분리할 수 있습니다.

핵심 규칙은 단순합니다.

- `ProviderManager`는 등록된 프로바이더를 순서대로 확인합니다.
- `supports(...)`가 `true`인 프로바이더만 인증 시도 대상이 됩니다.
- 하나의 프로바이더가 성공적으로 인증하면 그 결과를 반환하고 종료합니다.

이 구조를 이해하면 JSON 로그인과 JWT 인증을 같은 애플리케이션에 함께 넣더라도, 인증 필터와 토큰 타입만 분리하면 된다는 점이 보입니다.

<br />

---

## SecurityContextHolder와 인증 결과

인증이 성공한 뒤 가장 중요한 단계는 결과를 `SecurityContextHolder`에 저장하는 것입니다.

이 저장소는 현재 요청의 인증 상태를 공유하는 기준점입니다.

- 컨트롤러는 현재 사용자를 여기서 읽습니다.
- 인가 필터는 현재 권한을 여기서 확인합니다.
- 메서드 보안도 결국 이 컨텍스트를 기준으로 판단합니다.

실무에서 같이 봐야 하는 포인트는 아래와 같습니다.

| 항목 | 의미 |
| --- | --- |
| `SecurityContextHolder`는 기본적으로 `ThreadLocal` 기반입니다 | 요청 스레드 범위 안에서 인증 상태가 유지됩니다 |
| 요청이 끝나면 `SecurityContext`는 정리되어야 합니다 | 이전 요청의 인증 정보가 다음 요청으로 새면 안 됩니다 |
| 비동기 작업은 별도 전달이 필요할 수 있습니다 | 다른 스레드에서는 인증 정보가 자동으로 이어지지 않습니다 |
| 민감한 자격 증명은 지워질 수 있습니다 | 인증 후 비밀번호가 비어 보이는 것은 정상일 수 있습니다 |

특히 `ProviderManager`가 자격 증명을 지우는 동작은 디버깅할 때 자주 헷갈리는 지점입니다. 인증 성공 후 비밀번호가 `null`로 보인다면 이상 현상이라기보다 기본 동작일 가능성이 높습니다.

<br />

---

## 자주 발생하는 문제

| 문제 | 함께 확인할 항목 |
| --- | --- |
| 커스텀 로그인 필터를 만들었는데 인증이 끝나지 않습니다 | 필터가 `AuthenticationManager`에 위임하는지 |
| 특정 인증 방식이 전혀 호출되지 않습니다 | 해당 토큰을 지원하는 `AuthenticationProvider`가 등록됐는지 |
| 인증은 성공했는데 현재 사용자가 비어 있습니다 | `SecurityContextHolder`에 결과를 저장했는지 |
| JWT와 폼 로그인이 섞여 동작합니다 | 토큰 타입과 프로바이더 분리가 명확한지 |
| 인증 성공 후 비밀번호가 사라집니다 | `ProviderManager`의 credentials erase 동작인지 |

설정 한 줄만 보고는 원인을 찾기 어려운 이유도 여기에 있습니다.

현재 필터가 어떤 토큰을 만들었는지, 어떤 프로바이더가 선택되었는지, 최종 `Authentication`이 `SecurityContextHolder`에 저장되었는지를 함께 봐야 합니다.

<br />

---

## 점검 방법

1. 현재 인증 요청을 어떤 필터가 받고 있는지 확인합니다.
2. 필터가 어떤 `Authentication` 타입을 생성하는지 확인합니다.
3. `ProviderManager`에 어떤 `AuthenticationProvider`가 등록되어 있는지 확인합니다.
4. 실제로 어떤 프로바이더가 `supports(...)`와 `authenticate(...)`를 통과하는지 확인합니다.
5. 최종 인증 결과가 `SecurityContextHolder`에 저장되는지 확인합니다.

실제로 자주 보는 확인 포인트는 아래와 같습니다.

- `logging.level.org.springframework.security=DEBUG`
- 커스텀 필터의 `attemptAuthentication` 또는 `doFilterInternal` 로그
- `ProviderManager`와 `AuthenticationProvider`의 선택 흐름
- 인증 성공 직후 `SecurityContextHolder.getContext().getAuthentication()`

<br />

---

## 정리

이 문서에서 먼저 잡아야 할 것은 인증 방식의 종류보다 공통 구조입니다.

인증 필터가 자격 증명을 읽고, `AuthenticationManager`가 적절한 `AuthenticationProvider`를 찾고, 그 결과가 `SecurityContextHolder`에 저장된다는 흐름만 분명해져도 JSON 로그인, 세션 로그인, JWT 인증, 커스텀 인증을 같은 구조 안에서 이해할 수 있습니다.

여기에 더해 `ProviderManager`가 여러 프로바이더를 조율하고, 인증 성공 후 민감한 자격 증명을 지울 수 있으며, `SecurityContextHolder`가 요청 스레드 범위에서 인증 상태를 유지한다는 점까지 같이 이해하면 인증 문제를 설계와 디버깅 양쪽에서 훨씬 수월하게 다룰 수 있습니다.
