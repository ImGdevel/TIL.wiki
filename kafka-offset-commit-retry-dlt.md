Kafka에서 오프셋 커밋, 재시도, DLT는 각각 따로 배우기보다 하나의 흐름으로 이해하는 편이 좋습니다. 핵심 질문은 단순합니다. “실패했을 때 언제 다시 읽고, 언제 포기하고, 어디로 보낼 것인가”입니다.

<br />

---

## 한눈에 보기

| 항목 | 의미 | 실무 해석 |
| --- | --- | --- |
| Offset commit | 어디까지 처리했는지 기록 | 재시작 후 읽기 위치를 결정합니다 |
| Retry | 실패 시 다시 시도 | 일시적 오류와 영구 오류를 구분해야 합니다 |
| DLT | 끝내 실패한 메시지 보관 | 유실 대신 격리와 분석을 선택합니다 |
| AckMode | Spring Kafka 커밋 시점 제어 | 중복과 유실 trade-off에 직접 연결됩니다 |

<br />

---

## 소개

커밋되는 offset은 “다음에 소비할 메시지” 위치입니다. 즉, 마지막으로 처리한 메시지 offset 자체가 아니라 `lastProcessedOffset + 1`을 커밋해야 합니다.

이 의미를 실무적으로 풀면 아래와 같습니다.

- 먼저 커밋하고 나중에 처리하면 유실 위험이 커집니다
- 먼저 처리하고 나중에 커밋하면 중복 위험이 커집니다

그래서 오프셋 커밋은 단순한 저장 동작이 아니라, 중복과 유실 사이에서 어디에 무게를 둘지 결정하는 설계 포인트입니다.

<br />

---

## 전달 보장을 어떻게 이해할 것인가

| 모델 | 의미 | 대가 |
| --- | --- | --- |
| At-most-once | 중복은 적지만 유실 가능 | 먼저 커밋하는 쪽에 가깝습니다 |
| At-least-once | 유실은 줄지만 중복 가능 | 처리 후 커밋하는 쪽에 가깝습니다 |
| Exactly-once | 특정 조건에서 중복과 유실을 함께 제어 | 멱등성, 트랜잭션, 프레임워크 조건이 필요합니다 |

일반적인 애플리케이션 소비자는 보통 at-least-once 쪽으로 설계하는 경우가 많습니다. 그래서 멱등성 키, 중복 방지, 재처리 가능성이 함께 따라옵니다.

<br />

---

## Spring Kafka에서 보는 흐름

핵심 구조는 아래와 같습니다.

1. 리스너가 레코드를 처리합니다
2. 예외가 나면 `DefaultErrorHandler`가 개입합니다
3. 재시도 가능하면 backoff 후 다시 전달합니다
4. 더 이상 재시도하지 않으면 recoverer가 DLT로 보냅니다

예를 들어 아래처럼 구성합니다.

```java
factory.getContainerProperties().setAckMode(AckMode.RECORD);
factory.setCommonErrorHandler(
    new DefaultErrorHandler(
        new DeadLetterPublishingRecoverer(kafkaTemplate),
        new FixedBackOff(1000L, 2L)
    )
);
```

이 설정은 대략 “1초 간격으로 2번 재시도한 뒤, 계속 실패하면 recoverer로 넘긴다”는 뜻입니다.

<br />

---

## AckMode는 무엇을 바꾸는가

Spring Kafka에서는 `AckMode`가 offset commit 시점과 범위를 바꿉니다.

| AckMode | 해석 |
| --- | --- |
| `RECORD` | 레코드 단위로 더 세밀하게 다루기 좋습니다 |
| `BATCH` | 한 poll 결과를 묶어 처리합니다 |
| `MANUAL`, `MANUAL_IMMEDIATE` | 직접 커밋 시점을 제어합니다 |

오류 처리 예시에서 `AckMode.RECORD`를 자주 사용하는 이유는 실패 지점을 더 세밀하게 다루기 쉽기 때문입니다.

<br />

---

## DLT는 무엇을 위한 것인가

DLT는 “실패한 메시지를 포기한다”가 아니라, “본선 흐름에서 분리해 나중에 분석하고 재처리한다”에 가깝습니다.

이 패턴이 필요한 이유는 아래와 같습니다.

- 무한 재시도를 막습니다
- 정상 메시지 흐름을 계속 흘려보냅니다
- 실패 메시지를 따로 분석할 수 있습니다

즉, DLT는 실패를 숨기는 기능이 아니라 실패를 격리하는 기능입니다.

<br />

---

## 자주 발생하는 문제

### 1. 커밋 offset을 현재 레코드 offset으로 이해함

커밋 값은 “다음에 읽을 위치”입니다. 이 기준을 놓치면 재처리 위치가 틀어집니다.

### 2. 재시도 가능한 오류와 불가능한 오류를 구분하지 않음

역직렬화 실패, 타입 변환 실패처럼 재시도로 해결될 가능성이 낮은 오류는 빨리 DLT나 별도 처리로 분기하는 편이 낫습니다.

### 3. DLT만 만들고 소비/분석 경로를 안 만듦

DLT는 끝이 아니라 시작입니다. 누가 읽고, 어떻게 복구하고, 어떤 기준으로 재발행할지까지 정해야 합니다.

### 4. 수동 ack를 쓰면서 오류 처리기 설정을 따로 보지 않음

커밋 시점과 재전달 조건을 같이 봐야 합니다.

<br />

---

## 점검 질문

1. 이 소비자는 중복과 유실 중 무엇을 더 두려워하는가
2. 커밋 시점이 처리 완료 이후인가
3. 예외를 재시도 가능/불가능으로 나누었는가
4. DLT에 쌓인 메시지를 누가 어떻게 처리하는가
5. 멱등성 없이 at-least-once만 믿고 있지는 않은가

<br />

---

## 정리

오프셋 커밋, 재시도, DLT는 하나의 흐름입니다.

- offset commit은 읽기 위치를 결정합니다
- retry는 일시적 실패를 흡수합니다
- DLT는 끝내 실패한 메시지를 격리합니다

즉, 이 주제의 핵심은 Kafka API를 외우는 것이 아니라, 실패 시나리오를 어디까지 자동 복구하고 어디서 분리할지 정하는 데 있습니다.

<br />

---

## 참고자료

- [KafkaConsumer API](https://kafka.apache.org/34/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [Spring for Apache Kafka: Handling Exceptions](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html)
- [DeadLetterPublishingRecoverer API](https://docs.spring.io/spring-kafka/api/org/springframework/kafka/listener/DeadLetterPublishingRecoverer.html)
