Spring에서 서블릿 필터를 구현할 때는 단순히 동작만 만드는 것보다 어떤 베이스 클래스를 고를지 먼저 보는 편이 좋습니다. 특히 같은 요청에서 필터가 여러 번 실행되는 문제는 베이스 클래스 선택과 직접 연결됩니다.

<br />

---

## 한눈에 보기

| 클래스 | 특징 | 적합한 경우 |
| --- | --- | --- |
| `GenericFilterBean` | Spring Bean 통합만 제공하는 기본 필터 | 디스패치 제어를 직접 하려는 경우 |
| `OncePerRequestFilter` | 요청당 한 번 실행을 보장 | HTTP 요청 기준으로 중복 실행을 막고 싶은 경우 |

<br />

---

## 소개

`GenericFilterBean`은 Spring 환경과 잘 통합되는 기본 필터 베이스 클래스입니다. 반면 `OncePerRequestFilter`는 여기에 한 가지를 더 제공합니다. 같은 요청에 대해 필터가 한 번만 실행되도록 보장합니다.

이 차이는 JWT 인증 필터나 로깅 필터를 만들 때 바로 드러납니다. 필터가 `REQUEST`와 `FORWARD` 디스패치에서 모두 실행되면 같은 인증 조회나 로깅이 두 번 발생할 수 있기 때문입니다.

<br />

---

## GenericFilterBean

`GenericFilterBean`은 가장 기본적인 Spring 필터입니다.

- Spring Bean으로 다루기 쉽습니다.
- `@Autowired`, `@Value` 같은 의존성 주입이 자연스럽습니다.
- 추가 제약 없이 서블릿 필터처럼 동작합니다.

장점은 단순함이지만, 동시에 중복 실행 제어를 직접 해야 한다는 뜻이기도 합니다.

```java
public class JwtAuthenticationFilter extends GenericFilterBean {

    @Override
    public void doFilter(ServletRequest request,
                         ServletResponse response,
                         FilterChain chain)
            throws IOException, ServletException {
        // 필터 로직
        chain.doFilter(request, response);
    }
}
```

<br />

---

## OncePerRequestFilter

`OncePerRequestFilter`는 요청 속성에 이미 실행되었는지 표시하고, 같은 요청에서 다시 호출되면 로직을 건너뜁니다.

```java
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {
        // 필터 로직
        filterChain.doFilter(request, response);
    }
}
```

추가로 다음 훅을 통해 세밀한 제어도 가능합니다.

| 메서드 | 용도 |
| --- | --- |
| `shouldNotFilter()` | 특정 요청 자체를 스킵 |
| `shouldNotFilterAsyncDispatch()` | 비동기 디스패치 처리 여부 제어 |
| `shouldNotFilterErrorDispatch()` | 에러 디스패치 처리 여부 제어 |

<br />

---

## 왜 중복 실행이 문제가 되는가

중복 실행은 단순히 로그가 두 번 찍히는 문제로 끝나지 않습니다.

- DB 조회가 두 번 발생할 수 있습니다
- 토큰 검증이 중복될 수 있습니다
- SecurityContext 설정이 반복될 수 있습니다
- 필터 부작용이 두 번 적용될 수 있습니다

특히 인증 필터는 요청 초반에 실행되기 때문에 중복 비용이 전체 요청당 비용으로 바로 누적됩니다.

<br />

---

## 선택 기준

실무에서는 보통 다음 기준으로 정리할 수 있습니다.

| 질문 | 판단 |
| --- | --- |
| HTTP 요청당 한 번만 실행되면 충분한가 | `OncePerRequestFilter`가 기본 선택입니다 |
| 디스패치 종류별 제어를 직접 세밀하게 하려는가 | `GenericFilterBean`을 검토할 수 있습니다 |
| JWT 인증, 보안 컨텍스트 설정, 요청 상관관계 ID 같은 공통 필터인가 | 대부분 `OncePerRequestFilter`가 더 안전합니다 |

대부분의 웹 애플리케이션에서는 `OncePerRequestFilter`를 먼저 고려해도 크게 틀리지 않습니다.

<br />

---

## 자주 발생하는 문제

### 1. 같은 요청에서 필터가 두 번 실행됨

`GenericFilterBean`을 사용하면서 `FORWARD`, `INCLUDE`, `ERROR` 디스패치를 함께 타는 경우 자주 발생합니다.

### 2. OncePerRequestFilter면 무조건 한 번만 실행된다고 단순화함

비동기 디스패치나 에러 디스패치는 별도 제어 지점이 있으므로, 어떤 디스패치까지 포함할지 의도를 명확히 해야 합니다.

### 3. 필터 순서를 고려하지 않음

베이스 클래스 선택과 별개로 필터 체인 내 위치가 잘못되면 인증, 예외 처리, CORS 동작이 전부 달라질 수 있습니다.

<br />

---

## 점검 방법

필터를 설계할 때는 다음을 확인합니다.

1. 이 필터가 요청당 한 번만 실행되어야 하는가
2. 비동기 디스패치와 에러 디스패치에서 어떻게 동작해야 하는가
3. 중복 실행 시 비용이 커지는 작업이 들어 있는가
4. 필터 체인 내 순서가 의도한 위치에 있는가

<br />

---

## 정리

`GenericFilterBean`은 기본형이고, `OncePerRequestFilter`는 요청당 한 번 실행이라는 제약이 더해진 안전한 기본값에 가깝습니다.

보안, 인증, 공통 요청 처리 필터에서는 대체로 `OncePerRequestFilter`가 더 적합합니다. 반대로 디스패치 제어를 세밀하게 직접 다뤄야 하는 특별한 이유가 있을 때만 `GenericFilterBean`을 선택하는 편이 실무적으로 안정적입니다.
