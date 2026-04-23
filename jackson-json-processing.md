Jackson은 Java에서 JSON을 다룰 때 사실상 표준처럼 쓰이는 라이브러리입니다. Spring MVC와 Spring WebFlux도 기본적으로 Jackson을 통해 객체를 JSON으로 직렬화하고 다시 역직렬화합니다.

<br />

---

## 한눈에 보기

| 항목 | 의미 | 자주 보는 문제 |
| --- | --- | --- |
| 직렬화 | Java 객체 -> JSON | 순환 참조, 날짜 포맷, 민감 정보 노출 |
| 역직렬화 | JSON -> Java 객체 | 알 수 없는 필드, 타입 매핑 실패, Enum 처리 |
| 핵심 구성 | `ObjectMapper` | 설정이 산발적으로 흩어지면 일관성이 깨집니다 |
| 실무 원칙 | 엔티티보다 DTO 중심 | 도메인 모델이 직렬화 규칙에 오염되는 것을 막습니다 |

<br />

---

## 소개

Jackson의 역할은 단순합니다. Java 객체와 JSON 사이를 변환합니다. 하지만 실무에서 문제는 기본 변환보다 예외 케이스에서 많이 발생합니다.

- 양방향 연관관계 때문에 JSON이 무한히 커지는 경우
- `LocalDateTime`이 기대하지 않은 포맷으로 나가는 경우
- 외부 API가 보내는 필드가 조금만 달라도 역직렬화가 실패하는 경우

따라서 Jackson을 공부할 때는 API 사용법보다 어떤 문제를 어떻게 통제할지 중심으로 보는 편이 실무적입니다.

<br />

---

## 기본 구조

Jackson의 중심에는 `ObjectMapper`가 있습니다. 직렬화, 역직렬화, 네이밍 전략, 날짜 포맷, 알 수 없는 필드 처리 같은 설정을 모두 여기서 다룹니다.

```java
ObjectMapper mapper = new ObjectMapper();

String json = mapper.writeValueAsString(user);
User user = mapper.readValue(json, User.class);
```

컬렉션이나 제네릭 타입은 타입 소거 때문에 추가 정보가 필요합니다.

```java
List<User> users = mapper.readValue(
    jsonArray,
    new TypeReference<List<User>>() {}
);
```

단순 사용법 자체는 어렵지 않지만, 애플리케이션 전체에서 설정을 일관되게 유지하는 것이 더 중요합니다.

<br />

---

## 자주 보는 설정과 애노테이션

| 도구 | 용도 | 예시 |
| --- | --- | --- |
| `@JsonProperty` | JSON 필드명 지정 | `user_name` <-> `userName` 매핑 |
| `@JsonIgnore` | 특정 필드 제외 | 비밀번호, 내부 메타데이터 |
| `@JsonInclude` | `null` 또는 빈 값 제외 | 응답 JSON 간결화 |
| `@JsonFormat` | 날짜/시간 포맷 지정 | `yyyy-MM-dd HH:mm:ss` |
| `@JsonIgnoreProperties(ignoreUnknown = true)` | 알 수 없는 필드 무시 | 외부 API 유연 대응 |

전역 설정 예시는 다음과 같습니다.

```java
objectMapper.configure(
    DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES,
    false
);

objectMapper.setPropertyNamingStrategy(
    PropertyNamingStrategies.SNAKE_CASE
);
```

<br />

---

## 자주 발생하는 문제

### 1. 순환 참조

양방향 연관관계 엔티티를 그대로 응답에 노출하면 `A -> B -> A` 구조가 계속 순회되면서 무한 재귀가 발생할 수 있습니다.

대응 방식은 보통 다음과 같습니다.

- DTO로 변환해 필요한 필드만 내보냅니다
- `@JsonIgnore` 등으로 한쪽 참조를 끊습니다
- `@JsonManagedReference`, `@JsonBackReference`, `@JsonIdentityInfo`를 상황에 맞게 검토합니다

근본적으로는 엔티티를 그대로 응답으로 내보내지 않는 설계가 가장 단순합니다.

### 2. 날짜와 시간 포맷

`LocalDate`, `LocalDateTime`, `ZonedDateTime`은 포맷과 타임존 기대치가 다르면 바로 혼란이 생깁니다. 응답 기준 포맷과 타임존을 먼저 정한 뒤 애노테이션 또는 전역 설정으로 통일하는 편이 안전합니다.

### 3. 알 수 없는 필드와 계약 변화

외부 API는 필드를 추가하거나 이름을 바꾸는 경우가 있습니다. 계약이 엄격해야 하는 내부 API와 달리, 외부 연동에서는 `ignoreUnknown = true` 같은 완화 정책이 유용할 때가 많습니다.

### 4. Enum 매핑 문제

Enum의 `name()`을 그대로 외부 계약에 쓰면 이름 변경이 곧 호환성 파괴가 됩니다. 외부 노출용 코드를 별도로 두고 `@JsonValue`, `@JsonCreator`를 조합하는 방식이 더 안전합니다.

### 5. 제네릭 역직렬화

`List<MyDto>` 같은 타입은 런타임에 정보가 지워지므로 `TypeReference` 없이는 안전하게 읽을 수 없습니다.

<br />

---

## DTO 중심으로 보는 이유

Jackson 설정을 엔티티에 과하게 얹으면 도메인 모델이 외부 JSON 계약에 끌려가기 쉽습니다. 예를 들어 응답 필드 하나를 감추기 위해 엔티티에 `@JsonIgnore`를 붙이기 시작하면, 도메인과 API 표현이 점점 섞입니다.

그래서 보통은 다음 원칙이 안정적입니다.

- 요청 DTO와 응답 DTO를 분리합니다.
- 엔티티는 내부 모델로 유지합니다.
- Jackson 애노테이션은 가능하면 DTO 쪽에 둡니다.

<br />

---

## 점검 방법

실무에서는 다음을 확인합니다.

| 점검 항목 | 의미 |
| --- | --- |
| 직렬화/역직렬화 테스트 | 실제 API 계약과 코드가 일치하는지 검증합니다 |
| 날짜 포맷 테스트 | 타임존과 문자열 포맷이 일관적인지 확인합니다 |
| 순환 참조 여부 | 엔티티를 그대로 응답으로 내보내지 않는지 점검합니다 |
| ObjectMapper 설정 위치 | 전역 설정이 분산되지 않았는지 확인합니다 |
| 민감 정보 노출 | 응답 JSON에 포함되면 안 되는 필드가 없는지 봅니다 |

<br />

---

## 정리

Jackson 자체는 단순하지만, API 설계와 도메인 모델 경계를 어떻게 나누느냐에 따라 복잡도가 크게 달라집니다.

핵심만 정리하면 다음과 같습니다.

- `ObjectMapper` 설정은 일관되게 관리합니다.
- 엔티티보다 DTO 중심으로 직렬화를 설계합니다.
- 날짜, Enum, 알 수 없는 필드, 순환 참조를 주요 위험 지점으로 봅니다.

결국 Jackson 문제의 상당수는 라이브러리 사용법보다, 어떤 모델을 외부에 노출할지에 대한 설계 문제에서 시작합니다.
