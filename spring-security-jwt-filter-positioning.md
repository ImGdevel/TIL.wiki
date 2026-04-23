JWT 인증을 Spring Security에 붙일 때 가장 자주 막히는 지점은 토큰 파싱 코드가 아니라 위치입니다. 같은 검증 로직이라도 필터 체인에서 어디에 두느냐에 따라 인증이 되기도 하고, 익명 사용자로 남기도 하며, 예외 처리 방식도 달라집니다.

<br />

---

## 한눈에 보기

| 질문 | 일반적인 판단 | 이유 |
| --- | --- | --- |
| JWT 필터는 어디에 두는가 | `UsernamePasswordAuthenticationFilter` 앞 | 인가 판단 전에 `Authentication`을 만들어야 하기 때문입니다 |
| 어떤 베이스 클래스를 쓰는가 | 보통 `OncePerRequestFilter` | 요청당 한 번만 실행되는 편이 자연스럽습니다 |
| 토큰이 없거나 잘못되면 어떻게 하는가 | `SecurityContext`를 비워 두거나, 명시적으로 401 처리 | 서비스 정책에 따라 다르지만 흐름을 먼저 정해야 합니다 |
| 필터가 두 번 실행되면 무엇을 보나 | 컨테이너 중복 등록과 디스패치 타입 | 위치보다 먼저 이 문제가 나타날 수 있습니다 |

<br />

---

## 소개

JWT 인증 필터의 역할은 단순히 헤더를 읽는 데 있지 않습니다. 토큰을 검증하고, 사용자를 식별하며, `SecurityContext`에 인증 객체를 넣어 이후 필터와 컨트롤러가 현재 사용자를 읽을 수 있게 만드는 데 있습니다.

즉, JWT 필터는 인증을 “생성”하는 필터에 가깝습니다. 그래서 이미 인증이 끝난 뒤에 두면 늦고, 너무 앞에 두면 예외 처리나 요청 전처리 구조와 부딪힐 수 있습니다.

<br />

---

## JWT 필터가 체인 안에서 맡는 역할

JWT 기반 인증은 일반적으로 다음 순서로 이해하면 됩니다.

1. `Authorization` 헤더에서 토큰을 읽습니다.
2. 토큰 형식과 서명을 검증합니다.
3. 토큰에서 사용자 식별자나 권한 정보를 추출합니다.
4. 사용자 조회가 필요하면 조회합니다.
5. `Authentication` 객체를 만들어 `SecurityContextHolder`에 넣습니다.

이 작업이 끝나야 이후 인가 필터가 “현재 요청은 인증된 사용자 요청인가”를 판단할 수 있습니다.

<br />

---

## 왜 `UsernamePasswordAuthenticationFilter` 앞인가

Spring Security에서 기준점으로 자주 쓰는 필터가 `UsernamePasswordAuthenticationFilter`입니다. 폼 로그인 필터 그 자체가 중요한 것이 아니라, “인증 필터가 배치되는 대표 지점”이기 때문입니다.

JWT 필터는 보통 아래처럼 둡니다.

```java
http.addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
```

이렇게 두는 이유는 다음과 같습니다.

- 인가 판단 전에 인증이 준비되어 있어야 합니다.
- 익명 인증 필터나 최종 인가 필터보다 먼저 현재 사용자가 정해져야 합니다.
- JWT 인증은 폼 로그인 이전 대체 인증 경로처럼 동작하는 경우가 많습니다.

정리하면, JWT 필터는 “이미 인증된 사용자를 읽는 보조 필터”가 아니라 “현재 요청을 인증된 요청으로 바꾸는 필터”이므로 인증 필터 앞단에 위치하는 것이 자연스럽습니다.

<br />

---

## 기본 구현 구조

보통은 `OncePerRequestFilter`를 상속해 구현합니다.

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        String token = resolveToken(request);

        if (token != null && tokenProvider.validate(token)) {
            Authentication authentication = tokenProvider.getAuthentication(token);
            SecurityContextHolder.getContext().setAuthentication(authentication);
        }

        filterChain.doFilter(request, response);
    }
}
```

핵심은 세 가지입니다.

- 토큰이 있으면 인증을 만들고
- 토큰이 없으면 기존 흐름을 통과시키며
- 마지막에는 항상 다음 필터로 넘겨야 합니다

<br />

---

## 설계에서 먼저 정해야 하는 것

JWT 필터 구현 전에 아래 질문부터 정리하는 편이 좋습니다.

| 질문 | 의미 |
| --- | --- |
| 토큰이 없으면 익명 요청으로 둘 것인가 | 공개 API와 보호 API가 섞여 있으면 중요합니다 |
| 토큰이 잘못되면 즉시 401을 반환할 것인가 | 아니면 나중 인가 단계에서 처리할 것인지 정해야 합니다 |
| 사용자 조회를 DB에서 할 것인가, 토큰 정보만 신뢰할 것인가 | 성능과 권한 최신성에 영향을 줍니다 |
| 예외를 필터에서 직접 응답으로 바꿀 것인가 | `ExceptionTranslationFilter`와 경계를 정해야 합니다 |

이 정책이 먼저 정리되어야 구현이 흔들리지 않습니다.

<br />

---

## 자주 발생하는 문제

### 1. JWT 필터를 너무 늦게 둠

인가 판단이 이미 끝난 뒤 인증을 만들어도 의미가 없습니다. 결과적으로 토큰이 있어도 익명 사용자처럼 처리될 수 있습니다.

### 2. 같은 필터가 두 번 실행됨

`OncePerRequestFilter`를 쓰지 않았거나, 필터 Bean이 컨테이너와 Security 체인에 동시에 등록된 경우 자주 발생합니다.

### 3. 토큰이 없을 때도 무조건 예외를 던짐

모든 경로가 인증이 필요한 것이 아니라면 공개 API까지 모두 실패할 수 있습니다. 토큰 부재와 토큰 위조는 같은 상황이 아닙니다.

### 4. `SecurityContext`를 덮어쓰는 시점을 잘못 잡음

이미 인증이 설정된 요청에서 무조건 다시 인증을 세팅하면 다른 인증 흐름과 충돌할 수 있습니다.

### 5. 사용자 조회 비용이 요청마다 큼

JWT는 무상태 인증에 가깝지만, 매 요청마다 DB 조회를 붙이면 결국 상태 저장 인증처럼 비용이 커질 수 있습니다.

<br />

---

## 점검 방법

JWT 필터 문제를 추적할 때는 다음을 확인합니다.

1. 실제 필터 위치가 `UsernamePasswordAuthenticationFilter` 앞인지 확인합니다.
2. 필터가 요청당 몇 번 실행되는지 로그로 확인합니다.
3. 필터 실행 직후 `SecurityContextHolder`에 인증이 들어갔는지 확인합니다.
4. 인가 실패가 필터 이전 문제인지 이후 문제인지 구분합니다.
5. 토큰 없음, 토큰 만료, 토큰 위조를 서로 다른 케이스로 테스트합니다.

Spring Security 디버그 로그도 함께 보는 편이 좋습니다.

```yaml
logging:
  level:
    org.springframework.security: DEBUG
```

<br />

---

## 정리

JWT 인증 필터의 핵심은 구현보다 배치입니다.

- JWT 필터는 인증을 생성하는 필터입니다
- 그래서 보통 `UsernamePasswordAuthenticationFilter` 앞에 둡니다
- `OncePerRequestFilter`, 중복 등록 방지, 예외 처리 경계를 함께 설계해야 합니다

이 구조만 분명해져도 JWT 인증 문제의 상당수는 “토큰 라이브러리 문제”가 아니라 “필터 체인 설계 문제”였다는 점이 드러납니다.
