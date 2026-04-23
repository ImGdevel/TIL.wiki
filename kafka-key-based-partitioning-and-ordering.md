Kafka에서 순서를 이야기할 때 가장 먼저 분리해야 하는 것은 “topic 전체 순서”와 “partition 내부 순서”입니다. Kafka는 partition 내부에서만 순서를 보장하며, key는 그 순서 범위를 실무적으로 묶는 가장 중요한 도구입니다.

<br />

---

## 한눈에 보기

| 항목 | 의미 | 실무 해석 |
| --- | --- | --- |
| Key | partition 선택 기준 | 같은 엔티티를 같은 partition으로 모으기 쉽습니다 |
| Ordering | 기록 순서 보장 | partition 내부에서만 기대할 수 있습니다 |
| No key | 라운드로빈/기본 분배 가능 | 전체 순서는 더 약해집니다 |
| Same key | 같은 partition으로 갈 가능성 큼 | 엔티티 단위 순서 보장에 유리합니다 |

<br />

---

## 소개

같은 event key를 가진 이벤트는 같은 partition에 기록되고, 해당 topic-partition을 읽는 consumer는 기록된 순서를 그대로 읽습니다.

이 문장을 실무적으로 풀면 아래와 같습니다.

- key는 단순 조회 보조값이 아닙니다
- key는 순서 보장을 적용할 범위를 정합니다

예를 들어 `userId`를 key로 쓰면, 같은 사용자 이벤트는 같은 partition에 모이고 순서를 유지하기 쉬워집니다.

<br />

---

## Kafka는 어디까지 순서를 보장하는가

정답은 명확합니다.

- partition 내부 순서는 보장됩니다
- topic 전체 전역 순서는 보장되지 않습니다

그래서 아래는 맞는 기대입니다.

- 같은 key의 이벤트를 같은 partition에 보냈다
- 그 partition을 읽는 consumer는 그 순서를 그대로 본다

반대로 아래 기대는 틀릴 수 있습니다.

- topic 전체 이벤트가 생성 순서 그대로 모든 consumer에 보인다

<br />

---

## key를 주면 무슨 일이 생기는가

producer는 key를 기준으로 partition을 선택할 수 있습니다.

이것이 중요한 이유는 아래입니다.

- 같은 주문, 같은 사용자, 같은 계좌 같은 엔티티 단위 처리가 쉬워집니다
- 병렬성과 순서를 동시에 어느 정도 조절할 수 있습니다

예:

- `orderId` 기준 key -> 같은 주문 이벤트 순서 보장
- `userId` 기준 key -> 같은 사용자 상태 변경 순서 보장

즉, key는 “데이터를 어디로 보낼까”의 문제가 아니라, “어디까지 순서를 보장할까”의 문제입니다.

<br />

---

## key가 없으면 어떻게 되는가

key 없이 보내면 분배는 더 고르게 될 수 있지만, 같은 엔티티의 이벤트가 여러 partition으로 흩어질 수 있습니다. 그러면 특정 사용자나 주문 단위의 순서 보장은 약해집니다.

즉, 아래 trade-off가 생깁니다.

| 방식 | 장점 | 주의점 |
| --- | --- | --- |
| Key 없음 | 분산이 쉬울 수 있습니다 | 엔티티 단위 순서 보장이 약합니다 |
| Key 사용 | 순서 범위를 만들기 쉽습니다 | 특정 key 쏠림이 생길 수 있습니다 |

<br />

---

## 순서 보장을 위해 같이 봐야 할 것

key만 준다고 모든 문제가 끝나지는 않습니다.

아래도 함께 봐야 합니다.

- partition 수
- 특정 key 쏠림 여부
- producer 재시도/멱등성
- consumer 처리 순서와 병렬성

즉, 같은 key를 같은 partition으로 보내더라도, 소비자 코드가 내부에서 비동기 분기를 과하게 만들면 체감 순서가 깨진 것처럼 보일 수 있습니다.

<br />

---

## 자주 발생하는 문제

### 1. Kafka가 topic 전체 순서를 보장한다고 생각함

Kafka는 partition 내부 순서만 보장합니다.

### 2. key를 아무 기준 없이 선택함

엔티티 단위 순서를 지키고 싶은데 랜덤 key나 의미 없는 key를 쓰면 설계 목적이 흐려집니다.

### 3. 순서 보장만 보고 key를 너무 한쪽에 몰아줌

특정 hot key가 생기면 한 partition만 과열될 수 있습니다.

### 4. producer 쪽 순서는 맞는데 consumer 쪽 비동기 처리로 순서가 깨짐

Kafka가 준 순서와 애플리케이션 처리 순서는 다른 층입니다.

<br />

---

## 점검 질문

1. 이 이벤트는 어떤 엔티티 단위에서 순서가 중요한가
2. 그 엔티티 식별자를 key로 삼고 있는가
3. topic 전체 순서가 아니라 partition 단위 순서라는 점을 팀이 이해하는가
4. hot partition 위험은 없는가
5. consumer 내부 처리에서도 순서를 유지하고 있는가

<br />

---

## 정리

Kafka의 순서 보장은 key와 partition을 같이 봐야 이해할 수 있습니다.

- Kafka는 partition 내부에서만 순서를 보장합니다
- key는 같은 엔티티 이벤트를 같은 partition으로 보내는 기준입니다
- 따라서 key는 순서 보장 범위를 정의하는 도구입니다

즉, key 설계는 단순 파티셔닝 옵션이 아니라, 이벤트 처리 일관성을 어디까지 보장할지 결정하는 설계 선택입니다.

<br />

---

## 참고자료

- [Apache Kafka Introduction](https://kafka.apache.org/intro/)
- [Producer Configs](https://kafka.apache.org/documentation/#producerconfigs)
