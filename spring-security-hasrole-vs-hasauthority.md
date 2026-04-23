`hasRole`과 `hasAuthority`는 모두 Spring Security의 인가 표현식이지만, 같은 의미는 아닙니다.

둘의 차이는 결국 현재 authority 문자열을 어떤 규칙으로 해석하느냐에 있습니다. 메서드 이름만 다르다고 생각하면 금방 헷갈리고, 실제 비교 문자열을 먼저 보면 구조가 단순해집니다.

<br />

---

## 한눈에 보기

| 표현식 | 해석 방식 | 실제 검사 대상 |
| --- | --- | --- |
| `hasAuthority("ADMIN")` | 전달한 문자열을 그대로 검사합니다 | `ADMIN` |
| `hasRole("ADMIN")` | 기본 접두사 `ROLE_`를 붙여 검사합니다 | `ROLE_ADMIN` |

즉, 기본 설정에서는 아래 두 표현식이 같은 의미가 됩니다.

```java
hasRole("ADMIN")
hasAuthority("ROLE_ADMIN")
```

<br />

---

## 소개

Spring Security에서 권한 검사는 결국 `GrantedAuthority` 문자열 비교로 귀결됩니다.

- `hasAuthority`는 이 문자열을 직접 비교합니다.
- `hasRole`은 역할이라는 관례를 위해 기본 접두사 `ROLE_`를 붙여 비교합니다.

그래서 실무에서 자주 생기는 혼란은 대개 아래 패턴입니다.

- 데이터베이스에는 `ADMIN`만 저장했습니다.
- 코드에서는 `hasRole("ADMIN")`을 사용했습니다.
- 그런데 실제 검사는 `ROLE_ADMIN`을 찾기 때문에 실패합니다.

즉, 이 문제는 메서드 이름 차이보다 authority 문자열 설계 문제에 가깝습니다.

<br />

---

## `hasAuthority`

`hasAuthority`는 가장 직접적인 방식입니다. 현재 인증 객체가 특정 authority를 가지고 있는지 문자열 그대로 확인합니다.

```java
@PreAuthorize("hasAuthority('db')")
public void deleteResource() {
}
```

이 표현식은 현재 사용자의 authority 목록 안에 정확히 `db`가 있는지를 검사합니다.

이 방식이 잘 맞는 경우는 아래와 같습니다.

- 권한 문자열을 세밀하게 나누고 싶을 때
- `READ_PRIVILEGE`, `WRITE_PRIVILEGE`, `db` 같이 역할보다 더 작은 권한 단위를 쓸 때
- `ROLE_` 접두사 규칙에 덜 의존하고 싶을 때

즉, `hasAuthority`는 문자열을 직접 제어하고 싶은 경우에 더 자연스럽습니다.

<br />

---

## `hasRole`

`hasRole`은 역할 중심 표현식입니다. 전달한 값 앞에 기본적으로 `ROLE_`를 붙여 검사합니다.

```java
@PreAuthorize("hasRole('ADMIN')")
public void writeResource() {
}
```

위 표현식은 내부적으로 `ROLE_ADMIN` authority를 찾는 것과 같은 의미로 동작합니다.

| 코드 | 실제 검사 문자열 |
| --- | --- |
| `hasRole("USER")` | `ROLE_USER` |
| `hasRole("ADMIN")` | `ROLE_ADMIN` |

역할 계층이 분명한 애플리케이션에서는 이 표현식이 더 읽기 쉬운 경우가 많습니다.

<br />

---

## 언제 무엇을 쓸 것인가

실무에서는 아래 기준으로 나누면 크게 틀리지 않습니다.

| 상황 | 더 자연스러운 선택 | 이유 |
| --- | --- | --- |
| 사용자 역할을 단순하게 나누는 경우 | `hasRole` | 코드 의미가 더 직관적입니다 |
| 세밀한 권한 문자열을 직접 관리하는 경우 | `hasAuthority` | 접두사 규칙 없이 직접 제어할 수 있습니다 |
| 역할과 권한을 함께 쓰는 경우 | 둘 다 사용 가능 | 역할은 `hasRole`, 세부 권한은 `hasAuthority`로 분리하면 읽기 쉽습니다 |

예를 들어 아래처럼 조합할 수 있습니다.

```java
@PreAuthorize("hasAuthority('db') and hasRole('ADMIN')")
public void deleteResource() {
}
```

이 코드는 “관리자이면서 세부 권한도 있는 사용자”라는 의미를 더 분명하게 보여 줍니다.

<br />

---

## 자주 발생하는 문제

### 1. `hasRole("ADMIN")`인데 실제 권한은 `ADMIN`입니다

이 경우 기본 접두사 규칙 때문에 실패합니다. `hasRole("ADMIN")`은 `ROLE_ADMIN`을 찾기 때문입니다.

### 2. DB에는 `ROLE_ADMIN`, 코드에는 `hasAuthority("ADMIN")`을 씁니다

이 경우도 문자열이 다르므로 실패합니다. `hasAuthority`는 접두사를 자동으로 붙이지 않습니다.

### 3. 팀마다 역할과 권한 용어를 섞어 씁니다

`role`, `authority`, `permission`을 같은 뜻처럼 섞어 쓰면 코드와 데이터 설계가 쉽게 꼬입니다. 최소한 “역할은 `ROLE_` 접두사를 따른다” 또는 “우리는 접두사를 쓰지 않는다” 정도의 규칙은 먼저 정하는 편이 좋습니다.

<br />

---

## 접두사 규칙을 바꾸는 경우

Spring Security는 기본적으로 역할에 `ROLE_` 접두사를 사용합니다. 이 접두사는 커스터마이징할 수 있지만, 애플리케이션 전체 규칙이 흔들리기 쉬우므로 먼저 기본 규칙을 유지할지 검토하는 편이 낫습니다.

정말 특별한 이유가 없다면 아래 방향이 더 단순합니다.

- 역할은 `ROLE_ADMIN`, `ROLE_USER`처럼 저장합니다.
- 역할 검사는 `hasRole("ADMIN")`으로 읽기 좋게 씁니다.
- 세부 권한은 `hasAuthority("...")`로 분리합니다.

즉, 접두사를 없애는 것보다 규칙을 일관되게 유지하는 편이 운영 부담이 적습니다.

<br />

---

## 점검 질문

1. 현재 `GrantedAuthority`에 저장된 실제 문자열은 무엇인가
2. 이 검사는 역할을 보는가, 세부 권한을 보는가
3. 팀이 `ROLE_` 접두사 규칙을 일관되게 쓰고 있는가
4. `hasRole`과 `hasAuthority`를 같은 의미처럼 섞어 쓰고 있지는 않은가

<br />

---

## 정리

`hasAuthority`는 문자열을 그대로 비교합니다.  
`hasRole`은 기본적으로 `ROLE_` 접두사를 붙여 비교합니다.

그래서 차이는 단순합니다.

- 역할 중심이면 `hasRole`
- 세부 권한 중심이면 `hasAuthority`

문제가 생기는 이유도 단순합니다. 코드가 기대하는 권한 문자열과 실제 저장된 authority 문자열이 다르기 때문입니다. 결국 핵심은 메서드 선택보다 권한 네이밍 규칙을 일관되게 유지하는 데 있습니다.

<br />

---

## 참고자료

- [Spring Security 6.5 Reference: Authorize HTTP Requests](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/authorize-http-requests.html)
- [Spring Security 6.5 Reference: Method Security](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/method-security.html)
- [Spring Security 6.5 API: SecurityExpressionRoot](https://docs.spring.io/spring-security/reference/6.5/api/java/org/springframework/security/access/expression/SecurityExpressionRoot.html)
