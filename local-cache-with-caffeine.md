캐시를 설계할 때 가장 먼저 Redis를 떠올리기 쉽지만, 모든 캐시가 네트워크 너머에 있을 필요는 없습니다. 인스턴스 내부 메모리만으로 충분한 데이터라면 로컬 캐시가 더 단순하고 빠를 수 있습니다. Caffeine은 이런 로컬 캐시를 JVM 안에서 다룰 때 자주 선택되는 라이브러리입니다.

<br />

---

## 한눈에 보기

| 항목 | Local Cache | Redis 같은 분산 캐시 |
| --- | --- | --- |
| 저장 위치 | 애플리케이션 인스턴스 메모리 | 외부 캐시 서버 |
| 접근 비용 | 네트워크 없이 매우 빠름 | 네트워크 홉이 있습니다 |
| 데이터 일관성 | 인스턴스마다 다를 수 있음 | 여러 인스턴스가 공유 가능 |
| 장애 영향 | 인스턴스 재시작 시 사라짐 | 외부 인프라 운영이 필요함 |
| 적합한 데이터 | 읽기 위주, 인스턴스별 차이를 허용하는 값 | 여러 인스턴스가 같은 값을 봐야 하는 데이터 |

<br />

---

## 소개

로컬 캐시는 애플리케이션 안에서 직접 캐시를 유지하는 방식입니다. 설정값, 조회 빈도가 높은 참조 데이터, 약간의 지연 허용이 가능한 읽기 전용 데이터에는 잘 맞습니다.

Caffeine은 JVM 안에서 사용하는 고성능 캐시 라이브러리입니다. Spring에서는 `Spring Cache` 추상화와 함께 사용해 `@Cacheable`, `@CacheEvict` 같은 방식으로 적용하는 경우가 많습니다.

<br />

---

## 언제 로컬 캐시가 적합한가

아래 조건에 가깝다면 로컬 캐시를 먼저 검토할 수 있습니다.

- 인스턴스마다 캐시 내용이 달라도 괜찮습니다.
- 애플리케이션 재시작 시 캐시가 사라져도 치명적이지 않습니다.
- 읽기 비중이 높고 조회 비용이 반복적으로 큽니다.
- Redis까지 두기에는 운영 비용이 과합니다.

반대로 다음 조건이면 분산 캐시가 더 자연스럽습니다.

- 여러 인스턴스가 항상 같은 값을 봐야 합니다.
- 캐시 무효화가 인스턴스 전체에서 동시에 일어나야 합니다.
- 캐시가 애플리케이션 수명보다 오래 살아야 합니다.

<br />

---

## Spring에서 사용하는 방식

Spring에서는 보통 다음 순서로 붙입니다.

1. 캐시를 활성화합니다.
2. `CacheManager`를 설정합니다.
3. 서비스 메서드에 `@Cacheable`, `@CacheEvict`를 붙입니다.

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager cacheManager = new CaffeineCacheManager("userCache");
        cacheManager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(10_000)
            .expireAfterWrite(10, TimeUnit.MINUTES)
            .recordStats());
        return cacheManager;
    }
}
```

```java
@Service
public class UserService {

    @Cacheable(cacheNames = "userCache", key = "#userId")
    public UserDto getUser(Long userId) {
        return loadUserFromDatabase(userId);
    }

    @CacheEvict(cacheNames = "userCache", key = "#userId")
    public void updateUser(Long userId, UpdateUserRequest request) {
        updateUserInDatabase(userId, request);
    }
}
```

핵심은 캐시를 단순히 붙이는 것이 아니라, 어떤 데이터가 로컬 캐시에 적합한지 먼저 분류하는 일입니다.

<br />

---

## Caffeine에서 자주 보는 정책

| 정책 | 의미 | 언제 보는가 |
| --- | --- | --- |
| `maximumSize` | 최대 엔트리 수 제한 | 메모리 사용량을 제어할 때 |
| `expireAfterWrite` | 저장 후 일정 시간 지나면 만료 | TTL이 명확한 데이터 |
| `expireAfterAccess` | 마지막 접근 이후 일정 시간 지나면 만료 | 자주 쓰는 값만 오래 남기고 싶을 때 |
| `refreshAfterWrite` | 일정 시간 뒤 비동기 갱신 시도 | 오래된 값을 즉시 비우지 않고 부드럽게 갱신할 때 |
| `recordStats` | hit, miss 통계 수집 | 캐시 효율을 측정할 때 |

정책은 데이터 성격에 맞춰야 합니다. 예를 들어 사용자 설정처럼 변경 빈도가 낮은 값은 `expireAfterWrite`가 단순하고, 자주 읽히지만 가끔만 쓰이는 데이터는 `expireAfterAccess`가 더 자연스러울 수 있습니다.

<br />

---

## 자주 발생하는 문제

### 1. self-invocation 때문에 캐시가 적용되지 않음

Spring Cache는 AOP 프록시 기반입니다. 같은 클래스 내부에서 `this.method()`로 호출하면 프록시를 거치지 않아 `@Cacheable`이 동작하지 않을 수 있습니다.

### 2. 로컬 캐시를 분산 캐시처럼 기대함

로컬 캐시는 인스턴스별 캐시입니다. 한 서버에서 무효화해도 다른 서버의 캐시는 그대로 남아 있을 수 있습니다.

### 3. 캐시 무효화 기준 없이 TTL만 길게 잡음

캐시는 빨라지는 대신 오래된 데이터를 보여줄 수 있습니다. 데이터 변경 주기와 무효화 시점을 함께 설계하지 않으면 오히려 혼란이 커집니다.

### 4. hit ratio를 측정하지 않음

캐시는 붙였지만 실제로 효과가 있는지 모르는 상태가 가장 흔합니다. miss가 대부분이면 단지 복잡도만 추가된 상태일 수 있습니다.

<br />

---

## 점검 방법

운영에서는 다음을 봅니다.

| 지표 | 의미 |
| --- | --- |
| hit ratio | 캐시가 실제로 조회 비용을 줄이고 있는지 보여줍니다 |
| eviction 횟수 | 용량 정책이 너무 작지 않은지 확인합니다 |
| 평균 로딩 시간 | miss 시 실제 비용이 얼마나 큰지 판단합니다 |
| stale data 민원/오류 | 무효화 전략이 적절한지 점검합니다 |

설계 단계에서는 다음 질문이 중요합니다.

- 이 데이터는 인스턴스마다 달라도 괜찮은가
- 재시작 시 사라져도 되는가
- 캐시 무효화는 어떤 이벤트로 처리할 것인가
- `@Cacheable`이 프록시 경계를 제대로 타는가

<br />

---

## 정리

로컬 캐시는 Redis의 대체제가 아니라 다른 범주의 도구입니다.

- 네트워크 비용 없이 매우 빠르게 읽고 싶고
- 인스턴스별 차이를 허용할 수 있으며
- 캐시 생명주기가 애플리케이션과 같이 가도 괜찮다면

Caffeine 같은 로컬 캐시가 좋은 선택이 될 수 있습니다.

반대로 공유 일관성과 중앙 무효화가 중요하면 분산 캐시가 더 적합합니다. 결국 캐시 기술보다 먼저 정해야 하는 것은 데이터의 성격과 일관성 요구사항입니다.
