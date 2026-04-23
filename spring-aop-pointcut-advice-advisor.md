Spring AOP는 비즈니스 로직에 직접 섞기 애매한 공통 기능을 분리할 때 사용합니다. 로깅, 트랜잭션, 성능 측정, 보안 검사 같은 횡단 관심사를 코드 곳곳에 흩뿌리지 않고 한곳에서 적용할 수 있게 해줍니다.

<br />

---

## 한눈에 보기

| 용어 | 의미 | 질문으로 보면 |
| --- | --- | --- |
| Join Point | Advice를 적용할 수 있는 지점 | 어디서 개입할 수 있는가 |
| Pointcut | 실제 적용 대상을 고르는 조건 | 어디에 적용할 것인가 |
| Advice | 적용할 부가 기능 | 무엇을 할 것인가 |
| Advisor | Pointcut + Advice 조합 | 어떤 규칙으로 적용할 것인가 |

<br />

---

## 소개

Spring AOP의 목적은 명확합니다. 핵심 비즈니스 로직과 공통 부가 기능을 분리하는 것입니다.

예를 들어 성능 측정 코드를 모든 서비스 메서드에 직접 넣는 대신, 특정 메서드 집합에만 공통으로 적용할 수 있습니다.

```java
@Around("@annotation(LogExecutionTime)")
public Object measureTime(ProceedingJoinPoint pjp) throws Throwable {
    long start = System.currentTimeMillis();
    try {
        return pjp.proceed();
    } finally {
        long elapsed = System.currentTimeMillis() - start;
        log.info("elapsed={}ms", elapsed);
    }
}
```

Spring AOP는 프록시 기반입니다. 즉, 실제 객체를 감싸는 프록시가 메서드 호출을 가로채어 Advice를 실행합니다. 그래서 프록시를 통하지 않는 호출은 AOP가 적용되지 않는다는 점을 함께 이해해야 합니다.

<br />

---

## Pointcut: 어디에 적용할 것인가

Pointcut은 Advice를 적용할 대상을 고르는 규칙입니다. 실무에서는 `execution`, `@annotation`, `within`, `bean` 정도를 가장 자주 봅니다.

| 표현식 | 의미 | 예시 |
| --- | --- | --- |
| `execution(...)` | 메서드 실행 패턴 매칭 | 서비스 패키지의 모든 public 메서드 |
| `within(...)` | 특정 타입 또는 패키지 범위 | 특정 레이어 전체 적용 |
| `@annotation(...)` | 특정 애노테이션이 붙은 메서드 | `@Loggable` 메서드만 적용 |
| `bean(...)` | 특정 빈 이름 대상 | 특정 빈만 제한 적용 |

예시는 다음과 같습니다.

```java
@Pointcut("execution(* com.example.service..*.*(..))")
public void serviceLayer() {}

@Pointcut("@annotation(com.example.Loggable)")
public void loggableMethod() {}
```

복잡한 `execution` 표현식으로 모든 규칙을 한 번에 해결하려 하기보다, 의미 있는 커스텀 애노테이션을 기준으로 잡는 편이 유지보수에 유리한 경우가 많습니다.

<br />

---

## Advice: 무엇을 할 것인가

Advice는 실제 부가 기능입니다.

| Advice 종류 | 실행 시점 | 대표 용도 |
| --- | --- | --- |
| `@Before` | 대상 메서드 실행 전 | 입력 검증, 로깅 |
| `@AfterReturning` | 정상 종료 후 | 결과 로깅, 후처리 |
| `@AfterThrowing` | 예외 발생 시 | 예외 로깅, 공통 변환 |
| `@After` | 성공/실패와 무관하게 종료 후 | 자원 정리 |
| `@Around` | 실행 전후 전체 감싸기 | 성능 측정, 재시도, 트랜잭션과 유사한 제어 |

가장 강력한 것은 `@Around`이지만, 필요한 것보다 더 강한 Advice를 쓰면 흐름 이해가 어려워집니다. 단순 로그라면 `@Before`나 `@AfterReturning`이 더 읽기 쉽습니다.

<br />

---

## Advisor와 프록시 모델

Advisor는 Pointcut과 Advice를 묶은 적용 단위입니다. Spring 내부에서는 어떤 Pointcut에 어떤 Advice를 적용할지 Advisor를 기준으로 관리합니다.

중요한 점은 AOP가 프록시 기반이라는 사실입니다.

- 외부에서 빈을 호출할 때 프록시를 거치면 Advice가 적용됩니다.
- 같은 클래스 내부에서 `this.someMethod()`를 호출하면 프록시를 거치지 않아 적용되지 않을 수 있습니다.

이 특성은 `@Transactional`, `@Cacheable`, `@Async` 같은 Spring의 다른 선언형 기능을 이해할 때도 그대로 중요합니다.

<br />

---

## 자주 발생하는 문제

### 1. self-invocation

같은 클래스 내부 호출은 프록시를 통하지 않기 때문에 AOP가 적용되지 않을 수 있습니다. 내부 호출에 의존하는 구조라면 경계를 다시 나누는 편이 보통 더 낫습니다.

### 2. Pointcut이 너무 넓음

패키지 전체를 광범위하게 잡으면 원하지 않는 메서드까지 AOP가 적용될 수 있습니다. 특히 `@Around` Advice는 디버깅 비용이 큽니다.

### 3. AOP로 비즈니스 로직까지 숨김

AOP는 공통 관심사에 강하지만, 핵심 비즈니스 로직을 감추는 도구로 쓰면 코드 이해가 더 어려워집니다.

### 4. 프록시 한계를 모른 채 private 메서드나 내부 호출에 기대함

Spring AOP는 보통 public 메서드 중심으로 동작합니다. 따라서 적용 경계 자체를 먼저 명확히 보는 편이 안전합니다.

<br />

---

## 점검 방법

설계할 때는 다음을 확인합니다.

| 질문 | 의미 |
| --- | --- |
| 이 기능이 정말 횡단 관심사인가 | 비즈니스 핵심 로직이면 AOP보다 명시적 코드가 낫습니다 |
| 적용 대상을 애노테이션으로 표현할 수 있는가 | Pointcut 가독성을 높입니다 |
| self-invocation 가능성이 있는가 | 프록시 한계를 점검합니다 |
| `@Around`가 꼭 필요한가 | 더 단순한 Advice로 충분한지 봅니다 |

<br />

---

## 정리

Spring AOP는 결국 다음 세 문장으로 요약할 수 있습니다.

- Pointcut은 어디에 적용할지 정합니다.
- Advice는 무엇을 할지 정합니다.
- Advisor는 둘을 묶어 실제 적용 단위가 됩니다.

여기에 하나를 더 붙이면 실무에서 거의 충분합니다. Spring AOP는 프록시 기반이므로, 프록시를 거치지 않는 호출에는 적용되지 않을 수 있습니다. 이 한계를 이해하고 쓰면 AOP는 매우 강력하지만, 모른 채 쓰면 가장 디버깅하기 어려운 구조 중 하나가 됩니다.
