QueryDSL은 문자열 기반 JPQL을 줄이고, 컴파일 시점에 더 빨리 깨지게 만드는 도구입니다. 핵심은 “쿼리를 더 멋지게 쓰는 것”이 아니라, 조건 조합과 리팩터링이 잦은 조회 코드를 더 안전하게 유지하는 데 있습니다.

<br />

---

## 한눈에 보기

| 항목 | 의미 | 실무 해석 |
| --- | --- | --- |
| QueryDSL | 타입 안전 쿼리 DSL | 문자열 JPQL보다 리팩터링에 강합니다 |
| Q 타입 | 엔티티 메타모델 클래스 | 필드명을 문자열로 적지 않게 해줍니다 |
| `JPAQueryFactory` | 쿼리 생성 진입점 | 조회 코드를 일관되게 작성하기 좋습니다 |
| `offset` / `limit` | 페이지네이션 기본 도구 | 큰 오프셋에서는 비용이 커질 수 있습니다 |

<br />

---

## 소개

JPA에서 QueryDSL을 쓰는 이유는 보통 아래 두 가지입니다.

- 문자열 JPQL 대신 타입 안전한 조회 코드를 쓰기 위해
- 조건 조합이 많은 동적 조회를 메서드 체인으로 정리하기 위해

다만 QueryDSL이 성능 문제를 자동으로 해결해 주는 것은 아닙니다. QueryDSL은 “쿼리를 표현하는 방식”을 개선하는 도구이지, 잘못된 조인 전략이나 큰 오프셋 비용까지 감춰 주는 도구는 아닙니다.

<br />

---

## 핵심 구성

### Q 타입

QueryDSL은 엔티티를 기반으로 `QPost`, `QMember` 같은 메타모델 클래스를 생성합니다. 이 Q 타입 덕분에 필드명을 문자열로 적지 않아도 됩니다.

```java
QPost post = QPost.post;
```

이 방식의 장점은 필드명 변경 시 컴파일 단계에서 바로 깨진다는 점입니다.

### `JPAQueryFactory`

JPA에서 가장 자주 쓰는 시작점은 `JPAQueryFactory`입니다.

```java
List<Post> posts = queryFactory
    .selectFrom(post)
    .where(post.authorId.eq(authorId))
    .orderBy(post.id.desc())
    .fetch();
```

실무에서는 보통 커스텀 리포지토리에서 이 객체를 주입받아 조회 전용 메서드를 구성합니다.

### 조건 조합

QueryDSL의 강점은 조건을 작은 단위로 나눠 조합하기 쉽다는 점입니다.

```java
private BooleanExpression hasAuthorId(Long authorId) {
    return authorId == null ? null : post.authorId.eq(authorId);
}

private BooleanExpression titleContains(String keyword) {
    return keyword == null || keyword.isBlank() ? null : post.title.contains(keyword);
}
```

이런 방식은 검색 조건이 늘어날수록 차이가 커집니다.

<br />

---

## 페이지네이션에서 볼 것

`offset()`과 `limit()`은 가장 먼저 익혀야 하는 기본 도구입니다.

```java
List<Post> posts = queryFactory
    .selectFrom(post)
    .where(post.authorId.eq(authorId))
    .orderBy(post.id.desc())
    .offset(pageable.getOffset())
    .limit(pageable.getPageSize())
    .fetch();
```

이 방식은 단순하고 익숙하지만, 큰 페이지 번호로 갈수록 비용이 커질 수 있습니다. 데이터베이스는 원하는 구간만 읽는 것이 아니라 앞부분을 많이 건너뛰어야 할 수 있기 때문입니다.

그래서 아래 기준으로 나누는 편이 실용적입니다.

| 상황 | 더 자연스러운 선택 | 이유 |
| --- | --- | --- |
| 관리자 화면, 데이터 규모가 작음 | `offset` / `limit` | 구현이 단순합니다 |
| 무한 스크롤, 대용량 목록 | 커서 기반 페이지네이션 | 큰 오프셋 비용을 줄이기 쉽습니다 |

예를 들어 커서 기반은 아래처럼 구성할 수 있습니다.

```java
List<Post> posts = queryFactory
    .selectFrom(post)
    .where(post.id.lt(lastPostId))
    .orderBy(post.id.desc())
    .limit(pageSize)
    .fetch();
```

이때는 정렬 기준과 커서 기준이 일치해야 합니다.

<br />

---

## 카운트 쿼리는 별개로 보는 편이 안전합니다

복잡한 페이징은 아래 세 가지를 각각 설계하는 편이 안전합니다.

- 조회 쿼리
- 총 개수 쿼리
- 정렬 안정성

즉, 페이지네이션은 `fetch()` 하나로 끝나는 문제가 아니라, 조회와 집계를 나눠 보는 설계 문제에 가깝습니다.

<br />

---

## 자주 발생하는 문제

### 1. QueryDSL을 쓰면 성능도 같이 좋아진다고 생각함

그렇지 않습니다. 성능은 결국 SQL 형태, 인덱스, 조인 구조, 페이지네이션 방식이 결정합니다.

### 2. 큰 오프셋 페이지를 그대로 운영함

초기에는 문제없어 보여도 데이터가 쌓이면 조회가 점점 무거워질 수 있습니다.

### 3. 동적 정렬 필드를 사용자 입력 그대로 연결함

정렬 필드는 화이트리스트로 매핑하는 편이 안전합니다.

### 4. 조회 쿼리와 카운트 쿼리를 같은 복잡도로 유지함

화면용 조회와 총 개수 계산은 따로 보는 편이 더 안전할 때가 많습니다.

<br />

---

## 점검 질문

1. 이 조회는 문자열 JPQL보다 QueryDSL이 실제로 더 단순한가
2. 페이지네이션이 `offset` / `limit`로 충분한가
3. 정렬 기준과 커서 기준이 일치하는가
4. 총 개수 쿼리를 별도로 분리해야 하는가
5. 동적 정렬 필드를 화이트리스트로 제한하고 있는가

<br />

---

## 정리

QueryDSL의 핵심 가치는 타입 안전한 조회 코드와 동적 조건 조합입니다.

- 조회 코드가 문자열보다 리팩터링에 강해집니다
- 조건 조합이 많을수록 장점이 커집니다
- 하지만 성능 문제를 자동으로 해결해 주지는 않습니다

실무에서 중요한 포인트는 더 명확합니다.

- 큰 오프셋은 비용이 커질 수 있습니다
- 복잡한 카운트 쿼리는 별도로 다루는 편이 안전합니다
- 동적 정렬은 검증 없이 열어두면 위험할 수 있습니다

즉, QueryDSL은 “조회 코드를 안전하게 쓰는 도구”로 보면 가장 정확합니다.

<br />

---

## 참고자료

- [Querydsl Reference Guide](https://querydsl.com/static/querydsl/latest/reference/html/)
- [Querydsl Releases](https://querydsl.com/releases.html)
- [Querydsl 5.0.0 Discussion](https://github.com/querydsl/querydsl/discussions/2913)
- [Querydsl Deprecated API](https://querydsl.com/static/querydsl/5.0.0/apidocs/deprecated-list.html)
- [GitHub Advisory: Querydsl vulnerable to HQL injection through orderBy](https://github.com/advisories/GHSA-6q3q-6v5j-h6vg)
