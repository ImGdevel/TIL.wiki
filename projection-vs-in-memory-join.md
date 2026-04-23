Projection과 In-memory Join은 둘 다 “화면에 필요한 읽기 모델을 만든다”는 목적을 가질 수 있지만, 문제를 푸는 위치가 다릅니다. Projection은 데이터베이스 조회 단계에서 필요한 모양을 바로 만드는 방식이고, In-memory Join은 여러 조회 결과를 애플리케이션 메모리에서 조합하는 방식입니다.

<br />

---

## 한눈에 보기

| 항목 | Projection | In-memory Join |
| --- | --- | --- |
| 조합 위치 | DB 조회 단계 | 애플리케이션 메모리 |
| 반환 형태 | DTO / 인터페이스 projection | 여러 결과를 모아 조합한 DTO |
| 장점 | 필요한 컬럼만 읽기 좋습니다 | 조회 전략을 분리하기 쉽습니다 |
| 주의점 | 중첩 속성은 결국 join이 커질 수 있습니다 | 큰 결과를 메모리에서 합치면 비용이 커집니다 |

<br />

---

## 소개

Projection은 “쿼리 결과 모양”에 가깝고, In-memory Join은 “여러 쿼리 결과를 결합하는 방식”에 가깝습니다.

예를 들어 아래처럼 나눌 수 있습니다.

- 1차 조회: 게시글 목록
- 2차 조회: 작성자 정보 묶음
- 3차 조회: 좋아요 집계 묶음
- 메모리에서 `Map`으로 합치기

즉, 둘은 경쟁 관계라기보다 읽기 모델을 만드는 위치가 다른 전략입니다.

<br />

---

## Projection이 잘 맞는 경우

Projection은 읽기 전용 화면이나 API 응답에서 특히 강합니다.

```java
public record PostSummary(Long id, String title, String authorName) {
}

@Query("""
    select new com.example.PostSummary(p.id, p.title, a.name)
    from Post p
    join p.author a
    where p.deleted = false
    order by p.id desc
    """)
List<PostSummary> findSummaries();
```

그래서 아래 상황이면 projection이 먼저입니다.

- 화면이 요구하는 컬럼이 분명합니다
- 정렬, 필터링, 페이징을 DB에서 끝내는 편이 자연스럽습니다
- 엔티티 전체가 아니라 읽기 모델이 필요합니다

<br />

---

## In-memory Join이 잘 맞는 경우

In-memory Join은 모든 것을 DB join으로 해결하려다 row 폭발이나 페이징 깨짐이 생길 때 자주 선택합니다.

예를 들면 아래 같은 흐름입니다.

```java
List<Post> posts = postRepository.findPage(pageable);
List<Long> authorIds = posts.stream().map(Post::getAuthorId).distinct().toList();
Map<Long, AuthorDto> authors = authorRepository.findAllByIds(authorIds).stream()
    .collect(Collectors.toMap(AuthorDto::id, Function.identity()));

List<PostSummary> result = posts.stream()
    .map(post -> new PostSummary(post.getId(), post.getTitle(), authors.get(post.getAuthorId()).name()))
    .toList();
```

이 방식은 아래 상황에서 유리합니다.

- 한 번의 join으로 가져오면 중복 row가 너무 많아집니다
- 서로 다른 소스나 집계 결과를 함께 묶어야 합니다
- 화면에 필요한 데이터를 단계별로 수집하는 편이 더 명확합니다

즉, In-memory Join은 “DB join을 못 해서 쓰는 꼼수”라기보다, 읽기 모델을 2단계 이상으로 나누는 전략으로 봐야 합니다.

<br />

---

## 무엇이 더 효율적인가

정답은 하나가 아닙니다. 아래 기준으로 보는 편이 정확합니다.

| 상황 | 더 자연스러운 선택 | 이유 |
| --- | --- | --- |
| 단순 목록, 필요한 컬럼이 적음 | Projection | DB에서 바로 끝내는 편이 단순합니다 |
| 큰 1:N join 때문에 row가 불어남 | In-memory Join | 두세 번의 쿼리가 더 안정적일 수 있습니다 |
| 페이지네이션이 중요함 | Projection 또는 분리 조회 | 메모리 join 전에 조회 범위를 줄이는 편이 낫습니다 |
| 외부 집계/다른 저장소 데이터도 묶어야 함 | In-memory Join | DB 한 번으로 끝나지 않습니다 |

중요한 점은 아래입니다.

- Projection은 엔티티 전체를 읽지 않아도 됩니다
- In-memory Join은 join 비용을 DB 밖으로 옮기는 대신, 메모리와 네트워크 비용을 씁니다

그래서 “join 1번 vs 쿼리 2번”처럼 숫자로만 비교하면 안 됩니다. row 수, 중복 정도, 페이지 크기, 네트워크 비용을 함께 봐야 합니다.

<br />

---

## 자주 발생하는 문제

### 1. Projection인데 결국 엔티티 전체를 다 가져옴

중첩 속성은 join을 만들고 전체 nested property를 materialize할 수 있습니다. 즉, projection이라고 무조건 가벼운 것은 아닙니다.

### 2. In-memory Join으로 N+1을 숨김

여러 번 조회한다고 해서 다 같은 것은 아닙니다. `페이지 1건마다 추가 조회`가 되면 여전히 N+1입니다. 묶음 조회와 `Map` 조합으로 바뀌어야 의미가 있습니다.

### 3. 큰 결과를 통째로 메모리에서 합침

In-memory Join은 메모리 비용이 있습니다. 페이징 없이 큰 집합을 다 가져와 합치면 애플리케이션이 병목이 될 수 있습니다.

### 4. 수정 용도인데 Projection을 씀

Projection은 읽기 모델에 가깝습니다. 변경 감지가 필요한 작업이라면 엔티티를 다루는 편이 더 자연스럽습니다.

<br />

---

## 점검 질문

1. 이 화면은 엔티티가 필요한가, 읽기 전용 DTO면 충분한가
2. 중첩 join으로 row 수가 급격히 늘어나지는 않는가
3. In-memory Join을 하더라도 N+1이 아니라 묶음 조회인가
4. 페이지 범위를 줄인 뒤 조합하고 있는가
5. 수정 모델과 조회 모델을 섞고 있지는 않은가

<br />

---

## 정리

Projection은 DB 조회 단계에서 필요한 모양을 바로 만드는 전략이고, In-memory Join은 여러 조회 결과를 애플리케이션에서 조합하는 전략입니다.

- 단순 조회면 Projection이 먼저입니다
- row 폭발이나 단계적 조합이 필요하면 In-memory Join이 유리할 수 있습니다
- 둘은 경쟁 관계라기보다, 읽기 모델을 만드는 위치가 다른 전략입니다

즉, 핵심은 “어느 쪽이 더 멋진가”가 아니라, join 비용과 조합 비용을 어디에 둘지 선택하는 데 있습니다.

<br />

---

## 참고자료

- [Spring Data JPA Projections](https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html)
- [Spring Data JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Hibernate ORM User Guide 6.5](https://docs.hibernate.org/orm/6.5/userguide/html_single/)
