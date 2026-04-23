Facade Service는 여러 하위 컴포넌트의 복잡한 호출 순서를 감추고, 클라이언트에게 더 단순한 진입점을 제공하는 서비스 계층입니다. 복잡한 command/query 조합을 하나의 유즈케이스 단위로 묶는 용도로 이해하는 편이 자연스럽습니다.

<br />

---

## 한눈에 보기

| 항목 | 의미 | 실무 해석 |
| --- | --- | --- |
| Facade | 단순화된 인터페이스 | 복잡한 내부 조합을 감춥니다 |
| Service Layer | 애플리케이션 경계 | 유즈케이스 단위 진입점을 제공합니다 |
| Facade Service | 둘의 실무 조합 | 여러 서비스/핸들러/외부 의존성을 한곳에서 조정합니다 |
| CQRS와의 관계 | command/query를 묶는 조정층 | controller를 얇게 유지하기 좋습니다 |

<br />

---

## 소개

Facade 패턴은 복잡한 서브시스템 위에 단순한 인터페이스를 두는 구조입니다. 실무에서 `Facade Service`라고 부를 때는 아래 감각이 섞이는 경우가 많습니다.

- 내부에 여러 서비스와 핸들러가 있습니다
- 외부에서는 하나의 유즈케이스 API처럼 보입니다

즉, facade service는 도메인 규칙을 전부 끌어안는 신 객체가 아니라, “유즈케이스 조정용 애플리케이션 서비스”에 가깝게 쓰는 편이 맞습니다.

<br />

---

## 왜 필요한가

아래처럼 흐름이 복잡해질 때 facade service가 가치가 커집니다.

- 인증 확인
- 엔티티 조회
- command 실행
- 이벤트 발행
- 외부 알림 호출
- 읽기 모델 갱신

이 순서를 controller나 API endpoint에 그대로 두면 바깥 계층이 내부 조합에 강하게 결합됩니다. Facade Service는 이 조합을 한곳으로 모아 외부 인터페이스를 단순하게 만듭니다.

<br />

---

## CQRS와 함께 볼 때

facade service는 아래처럼 쓰일 수 있습니다.

- command handler 여러 개를 조정합니다
- query service와 command service 사이의 흐름을 정리합니다
- 트랜잭션 경계와 후속 이벤트 발행 순서를 조정합니다

예:

```java
public class OrderFacadeService {

    public OrderResult placeOrder(PlaceOrderRequest request) {
        Order order = orderCommandService.create(request);
        paymentCommandService.reserve(order);
        orderEventPublisher.publishCreated(order);
        return orderQueryService.toResult(order.getId());
    }
}
```

여기서 facade service의 역할은 “모든 비즈니스 규칙을 직접 구현”하는 것이 아니라, 각 전용 서비스의 호출 순서와 유즈케이스 경계를 정하는 것입니다.

<br />

---

## 무엇을 하면 안 되는가

Facade Service는 편리하지만 쉽게 비대해질 수 있습니다.

### 1. 신 객체가 되는 경우

모든 로직과 모든 규칙을 facade 하나에 몰아넣으면, 단순화가 아니라 집중된 복잡도만 남습니다.

### 2. 도메인 규칙까지 전부 가져오는 경우

Facade는 조정자이지, 모든 도메인 로직의 본체가 아닙니다. 핵심 규칙은 도메인 서비스/엔티티/핸들러 쪽에 남기는 편이 낫습니다.

### 3. 읽기와 쓰기 책임이 모호해지는 경우

CQRS를 쓰는 경우에는 facade가 command/query를 모두 연결하더라도, 내부 책임 경계는 유지하는 편이 좋습니다.

<br />

---

## 언제 잘 맞는가

| 상황 | Facade Service가 잘 맞는 이유 |
| --- | --- |
| controller가 orchestration 코드로 비대해짐 | 진입점 단순화가 가능합니다 |
| 하나의 유즈케이스가 여러 내부 서비스 호출을 필요로 함 | 호출 순서를 한곳에서 정리할 수 있습니다 |
| CQRS에서 여러 handler/service를 조정해야 함 | 외부 인터페이스를 유즈케이스 단위로 유지하기 좋습니다 |
| 외부 시스템 호출과 내부 도메인 작업을 함께 묶어야 함 | 조정층으로 분리하기 좋습니다 |

<br />

---

## 점검 질문

1. 이 facade는 유즈케이스 진입점인가, 아니면 모든 것을 모은 신 객체인가
2. 핵심 도메인 규칙이 facade 안에 과하게 들어가 있지는 않은가
3. controller가 알 필요 없는 내부 조합을 facade가 감추고 있는가
4. CQRS를 쓰는 경우 내부 command/query 책임은 유지되고 있는가
5. facade를 여러 개로 나누는 편이 더 자연스럽지는 않은가

<br />

---

## 정리

Facade Service는 복잡한 내부 조합을 단순한 유즈케이스 인터페이스 뒤에 숨기는 애플리케이션 계층입니다.

- controller를 얇게 유지하는 데 도움이 됩니다
- 여러 서비스/핸들러 호출 순서를 정리합니다
- CQRS와 함께 쓸 때 조정층으로 유용합니다

즉, Facade Service의 핵심은 “많이 아는 서비스”가 아니라, “바깥에서 볼 때 단순한 진입점”을 만드는 데 있습니다.

<br />

---

## 참고자료

- [Facade pattern - Refactoring.Guru](https://refactoring.guru/design-patterns/facade)
- [Service Layer - Martin Fowler](https://martinfowler.com/eaaCatalog/serviceLayer.html)
