`Fetch Join`, `EntityGraph`, `BatchSize`는 모두 N+1 문제를 줄이기 위해 자주 꺼내는 도구이지만, 같은 계층의 해결책은 아닙니다. 셋 다 “연관 데이터를 언제, 어떤 폭으로 읽을 것인가”를 다루지만, 쿼리 모양과 페이징 안정성은 크게 다릅니다.

<br />

---

## 한눈에 보기

| 항목 | Fetch Join | EntityGraph | Batch Size |
| --- | --- | --- | --- |
| 접근 방식 | JPQL/HQL에서 join fetch | fetch plan 선언 | 지연 로딩 묶음 조회 |
| 로딩 시점 | 즉시 | 즉시 | 접근 시점 |
| 장점 | 한 번에 로드하기 직관적입니다 | 쿼리 메서드에 fetch plan을 붙이기 쉽습니다 | LAZY와 페이징을 유지하기 좋습니다 |
| 주의점 | 1:N와 페이징이 잘 충돌합니다 | 역시 1:N에서 row 증가 문제를 피하지 못합니다 | 쿼리 수를 1회로 만들지는 못합니다 |

<br />

---

## 소개

세 전략의 차이는 아래처럼 기억하면 됩니다.

- 지금 이 쿼리에서 당장 같이 읽고 싶다: `Fetch Join`
- 쿼리 메서드 수준에서 fetch plan을 선언하고 싶다: `EntityGraph`
- LAZY는 유지하되 N+1을 완화하고 싶다: `Batch Size`

<br />

---

## Fetch Join

`Fetch Join`은 가장 직관적입니다.

```java
@Query("""
    select p
    from Post p
    join fetch p.author
    where p.id = :id
    """)
Optional<Post> findDetail(Long id);
```

장점은 분명합니다.

- 지금 필요한 연관 데이터를 한 쿼리로 명시합니다
- 단건 상세 조회에서 읽기 쉽습니다

하지만 컬렉션까지 fetch join으로 당기면 부모 row가 자식 수만큼 늘어날 수 있습니다. 그래서 목록 조회와 페이징에서는 쉽게 문제가 생깁니다.

<br />

---

## EntityGraph

`@EntityGraph`는 fetch-graph와 load-graph를 지정하는 방식입니다.

```java
@EntityGraph(attributePaths = { "author" })
Optional<Post> findById(Long id);
```

장점은 아래와 같습니다.

- 쿼리 문자열을 크게 바꾸지 않고 fetch plan을 붙일 수 있습니다
- repository 메서드 단위로 의도를 드러내기 쉽습니다
- ad hoc graph도 정의할 수 있습니다

하지만 `EntityGraph`라고 해서 1:N의 물리적 현실이 사라지는 것은 아닙니다. 결국 많은 컬렉션을 한 번에 물고 오면 row 증가, 중복, 메모리 사용량 문제는 여전히 남습니다.

<br />

---

## Batch Size

`@BatchSize`나 `hibernate.default_batch_fetch_size`는 지연 로딩 대상을 여러 개 묶어 가져오는 도구입니다.

```java
@OneToMany(mappedBy = "post", fetch = FetchType.LAZY)
@BatchSize(size = 50)
private List<Comment> comments = new ArrayList<>();
```

또는 전역으로 설정할 수 있습니다.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 50
```

장점은 아래입니다.

- LAZY를 유지할 수 있습니다
- 여러 연관 대상을 `IN (...)` 형태로 묶어 가져와 N+1을 완화합니다
- 목록 조회와 페이징에서 상대적으로 안정적입니다

단점도 분명합니다.

- 결국 쿼리 수를 완전히 1회로 만들지는 않습니다
- 적절한 batch 크기 튜닝이 필요합니다

<br />

---

## 어떤 상황에 무엇을 쓰는가

| 상황 | 더 자연스러운 선택 | 이유 |
| --- | --- | --- |
| 단건 상세에서 `N:1` 몇 개 같이 읽기 | `Fetch Join` 또는 `EntityGraph` | 한 번에 당겨와도 폭발이 크지 않습니다 |
| 목록 + 페이징 + `1:N` 컬렉션 | `Batch Size` 또는 두 단계 조회 | row 폭발을 피하기 쉽습니다 |
| 읽기 전용 화면에 필요한 컬럼만 조회 | DTO Projection | 엔티티 그래프 자체를 줄이는 편이 낫습니다 |
| Repository 메서드에 fetch plan 선언 | `EntityGraph` | 의도 표현이 깔끔합니다 |

<br />

---

## 왜 1:N와 페이징에서 문제가 생기는가

게시글 20개를 페이지로 가져오고 싶다고 가정해도, 각 게시글에 댓글이 여러 개 있으면 실제 SQL row 수는 훨씬 커질 수 있습니다.

즉, 기대는 이렇습니다.

- 게시글 20행

실제는 이렇습니다.

- 게시글 20개 × 댓글 수만큼 join row 생성

그래서 1:N 컬렉션을 즉시 당기는 전략은 목록 페이지보다 상세 화면에 더 잘 맞습니다. 목록 페이지는 보통 아래 조합이 더 안정적입니다.

- 루트 엔티티 페이징
- 연관 엔티티 묶음 조회
- 필요 시 DTO 조합

<br />

---

## 자주 발생하는 문제

### 1. `Fetch Join` 하나로 모든 연관을 해결하려 함

단건 상세에서는 편하지만, 목록/페이징/복수 컬렉션으로 가면 쉽게 무거워집니다.

### 2. `EntityGraph`면 페이징도 안전하다고 생각함

선언 방식이 달라졌을 뿐, 많은 컬렉션을 같이 당기는 비용 구조는 여전히 남습니다.

### 3. `Batch Size`를 성능 만능키처럼 씀

`Batch Size`는 N+1 완화 도구입니다. 잘 맞는 경우가 많지만, 결국 어떤 데이터를 읽는지와 결과 폭이 더 중요합니다.

### 4. 목록 조회와 상세 조회에 같은 전략을 강제로 씀

상세 화면에 맞는 fetch plan과 목록 화면에 맞는 fetch plan은 다를 때가 많습니다.

<br />

---

## 점검 질문

1. 이 조회는 상세인가, 목록인가
2. 페이징이 필요한가
3. 컬렉션(`1:N`)을 같이 읽는가
4. 엔티티 그래프 자체가 아니라 DTO projection이 더 자연스러운가
5. `default_batch_fetch_size`를 기준 전략으로 두고 필요한 곳만 즉시 로딩으로 올리는 편이 더 단순한가

<br />

---

## 정리

`Fetch Join`, `EntityGraph`, `Batch Size`는 모두 N+1 완화에 쓰이지만, 최적 해법은 상황에 따라 다릅니다.

- 단건 상세: `Fetch Join` / `EntityGraph`
- 목록 + 페이징: `Batch Size` 또는 분리 조회
- 읽기 전용 화면: DTO projection도 적극 고려

즉, 질문은 “무엇이 최고인가”가 아니라, “이 조회에서 row 폭발과 페이징 안정성을 어떻게 다룰 것인가”여야 합니다.

<br />

---

## 참고자료

- [Hibernate ORM User Guide 6.5](https://docs.hibernate.org/orm/6.5/userguide/html_single/)
- [Spring Data JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Data JPA EntityGraph API](https://docs.spring.io/spring-data/jpa/docs/current-SNAPSHOT/api/org/springframework/data/jpa/repository/EntityGraph.html)
