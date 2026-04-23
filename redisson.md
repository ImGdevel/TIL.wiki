Redisson은 Redis를 단순 key-value 저장소로 쓰는 수준을 넘어, Java 애플리케이션이 분산 락과 분산 자료구조를 더 높은 수준의 API로 다루게 해 주는 클라이언트 라이브러리입니다. 핵심은 “Redis 명령을 직접 다루지 않고 Java 동시성 도구처럼 쓴다”는 데 있습니다.

<br />

---

## 한눈에 보기

| 항목 | 의미 | 실무 해석 |
| --- | --- | --- |
| Redisson | Redis/Valkey Java client | 고수준 분산 도구를 제공합니다 |
| `RLock` | 분산 락 | 다중 서버 환경 임계 구역 제어에 씁니다 |
| Watchdog | 락 만료 연장 | 락 소유 프로세스가 살아 있는 동안 만료를 연장합니다 |
| Distributed Objects | `RMap`, `RSet` 등 | 분산 자료구조처럼 사용할 수 있습니다 |
| Reactive / Async API | 다양한 호출 모델 | Spring/비동기 환경과도 잘 맞습니다 |

<br />

---

## 소개

Redisson은 Redis와 Valkey 기반의 Java client이자 real-time data platform으로 소개됩니다. 실무에서 많이 체감되는 영역은 크게 두 가지입니다.

- 분산 락과 동시성 도구
- Redis 자료구조를 Java 친화적인 API로 다루는 기능

그래서 Redisson은 아래 상황에서 자주 등장합니다.

- 다중 서버 환경에서 분산 락이 필요합니다
- Redis 기반 공유 상태를 Java 컬렉션처럼 다루고 싶습니다
- Spring Cache, Session, Executor 같은 상위 통합이 필요합니다

<br />

---

## 분산 락에서 왜 많이 쓰이는가

Redisson은 `RLock`을 통해 분산 락을 제공합니다.

```java
RLock lock = redissonClient.getLock("order-lock");
lock.lock();
try {
    // 임계 영역
} finally {
    lock.unlock();
}
```

중요한 부분은 아래입니다.

- lock owner가 살아 있는 동안 watchdog이 만료 시간을 연장합니다
- 기본 watchdog timeout은 30초입니다
- `leaseTime`을 직접 지정해 자동 해제를 설정할 수도 있습니다
- 락을 획득한 thread만 unlock할 수 있습니다

즉, Redisson 락은 단순 `SETNX` 래퍼가 아니라, Java `Lock`처럼 다루면서 장애 상황까지 어느 정도 보완한 도구로 볼 수 있습니다.

<br />

---

## Watchdog을 이해해야 하는 이유

watchdog은 락을 잡은 Redisson 인스턴스가 살아 있으면 만료 시간을 계속 연장해, 작업 시간이 예상보다 길어져도 락이 너무 빨리 풀리지 않게 도와줍니다.

하지만 이것이 무조건 좋은 것만은 아닙니다.

- 작업 시간이 길고 장애 탐지가 늦으면 락 보유 시간이 길어질 수 있습니다
- `leaseTime`을 직접 주는 경우와 watchdog 기본 동작을 혼동하면 예상 밖의 락 해제가 일어날 수 있습니다

즉, Redisson 락은 편리하지만, “자동으로 다 안전하다”가 아니라 동작 모델을 이해하고 써야 합니다.

<br />

---

## 어떤 자료구조를 제공하는가

Redisson은 Redis 구조를 Java 컬렉션/동시성 도구로 매핑합니다.

예:

- `RMap`
- `RSet`
- `RQueue`
- `RAtomicLong`
- `RSemaphore`
- `RCountDownLatch`

이런 API의 장점은 명확합니다.

- Redis 명령어를 직접 조립하지 않아도 됩니다
- Java 개발자가 더 익숙한 방식으로 분산 상태를 다룰 수 있습니다

다만 자료구조 추상화가 있다고 해서 네트워크/분산 비용이 사라지는 것은 아닙니다. 여전히 원격 저장소 호출이라는 점을 잊으면 안 됩니다.

<br />

---

## 실무에서 언제 좋은가

| 상황 | Redisson이 자연스러운 이유 |
| --- | --- |
| 주문/결제 중복 방지 | `RLock`으로 임계 구역을 제어하기 쉽습니다 |
| 배치 단일 실행 | 서버 여러 대 중 하나만 실행하게 만들기 좋습니다 |
| 분산 상태 공유 | `RMap`, `RBucket` 등으로 상태를 공유하기 쉽습니다 |
| Java 동시성 코드를 분산 환경으로 확장 | API 감각이 유사합니다 |

즉, Redisson은 “분산 락 라이브러리”로만 보기보다, Redis 기반의 Java 친화 분산 도구 상자처럼 보는 편이 맞습니다.

<br />

---

## 자주 발생하는 문제

### 1. Redisson 락이면 모든 분산 락 문제가 해결된다고 생각함

락은 여전히 비즈니스 경계, 장애 처리, 시간 제한을 같이 설계해야 합니다.

### 2. Watchdog과 `leaseTime`을 혼동함

둘의 동작 모델이 다르므로, 작업 시간이 긴 코드에서는 의도적으로 선택해야 합니다.

### 3. 로컬 컬렉션처럼 사용함

`RMap`, `RSet`은 편리하지만 여전히 네트워크와 직렬화 비용이 있습니다.

### 4. RedLock을 기본 선택처럼 생각함

Redisson 공식 문서는 RedLock 객체가 deprecated라고 명시하고 있습니다. 현재는 `RLock`과 `RFencedLock` 쪽을 먼저 보는 편이 맞습니다.

<br />

---

## 점검 질문

1. 이 문제는 정말 락이 필요한가
2. watchdog 기본 동작과 `leaseTime` 중 무엇이 더 맞는가
3. 락 획득 실패 시 fallback 전략이 있는가
4. 분산 자료구조를 로컬 메모리처럼 사용하고 있지는 않은가
5. `RFencedLock`처럼 더 강한 토큰 기반 접근이 필요한가

<br />

---

## 정리

Redisson은 Redis를 Java 개발자 입장에서 더 높은 수준의 분산 도구로 다루게 해 주는 라이브러리입니다.

- `RLock`으로 분산 락을 제공합니다
- watchdog으로 락 만료를 보완합니다
- `RMap`, `RSet` 같은 분산 자료구조를 제공합니다
- async/reactive API도 지원합니다

즉, Redisson의 강점은 Redis 명령 자체보다, 분산 문제를 Java 친화적인 추상화로 가져오는 데 있습니다.

<br />

---

## 참고자료

- [Redisson Reference Guide](https://redisson.pro/docs/)
- [Locks and synchronizers - Redisson Reference Guide](https://redisson.pro/docs/data-and-services/locks-and-synchronizers/index.html)
