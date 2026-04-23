Promise는 JavaScript 비동기 처리의 기본 단위입니다. 단순히 콜백을 다른 문법으로 바꾼 것이 아니라, 비동기 작업의 성공과 실패를 값처럼 연결하고 합성할 수 있게 만든 추상화에 가깝습니다.

<br />

---

## 한눈에 보기

| 상태 | 의미 | 전이 시점 |
| --- | --- | --- |
| `pending` | 아직 결과가 정해지지 않음 | Promise 생성 직후 |
| `fulfilled` | 작업 성공 | `resolve` 호출 |
| `rejected` | 작업 실패 | `reject` 호출 또는 예외 발생 |

핵심 메서드는 다음 세 가지로 정리할 수 있습니다.

| 메서드 | 역할 |
| --- | --- |
| `then` | 성공 결과를 다음 작업으로 연결합니다 |
| `catch` | 실패를 처리합니다 |
| `finally` | 성공/실패와 무관한 마무리 작업을 둡니다 |

<br />

---

## 소개

비동기 작업은 결과가 바로 나오지 않습니다. 네트워크 요청, 파일 읽기, 타이머, 사용자 입력은 모두 시간이 걸립니다. Promise는 이 작업이 나중에 끝났을 때 결과를 어떻게 이어서 처리할지 표준화합니다.

콜백만으로도 비동기 처리는 가능하지만, 작업이 중첩될수록 흐름이 깊게 안으로 들어가고 에러 처리가 흩어지기 쉽습니다. Promise는 이 흐름을 체인 형태로 평평하게 만들어 줍니다.

<br />

---

## 왜 Promise가 필요한가

콜백 기반 코드는 이런 형태로 쉽게 늘어납니다.

```javascript
getUserData(userId, function(error, user) {
  if (error) return handleError(error);

  getOrders(user.id, function(error, orders) {
    if (error) return handleError(error);

    getOrderDetails(orders[0].id, function(error, details) {
      if (error) return handleError(error);
      console.log(details);
    });
  });
});
```

Promise를 쓰면 흐름을 한 줄씩 연결할 수 있습니다.

```javascript
getUserData(userId)
  .then(user => getOrders(user.id))
  .then(orders => getOrderDetails(orders[0].id))
  .then(details => console.log(details))
  .catch(error => handleError(error));
```

차이는 단순히 들여쓰기만이 아닙니다. 각 단계가 같은 약속 모델로 연결되기 때문에 합성과 에러 전파가 더 일관됩니다.

<br />

---

## 기본 구조

Promise는 `resolve`와 `reject`를 통해 성공과 실패를 알립니다.

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("done");
  }, 1000);
});
```

상태는 한 번 `fulfilled` 또는 `rejected`가 되면 다시 바뀌지 않습니다. 이 불변성이 비동기 흐름을 예측 가능하게 만듭니다.

```javascript
promise
  .then(value => console.log(value))
  .catch(error => console.error(error))
  .finally(() => console.log("finished"));
```

<br />

---

## 자주 쓰는 패턴

### 체이닝

`then`에서 값을 반환하면 다음 `then`으로 전달됩니다. Promise를 반환하면 그 Promise가 끝난 뒤 다음 단계가 이어집니다.

### 병렬 처리

여러 비동기 작업을 동시에 기다릴 때는 `Promise.all`을 사용합니다.

```javascript
Promise.all([fetchUser(), fetchOrders(), fetchCoupons()])
  .then(([user, orders, coupons]) => {
    // 모든 작업 성공 후 처리
  });
```

### 일부 실패를 허용하는 처리

성공과 실패를 모두 모아야 할 때는 `Promise.allSettled`가 더 적합합니다.

<br />

---

## async/await와의 관계

`async/await`는 Promise를 더 읽기 쉬운 형태로 다루기 위한 문법입니다. 내부적으로는 Promise 위에서 동작합니다.

```javascript
async function loadUser() {
  try {
    const user = await fetchUser();
    const orders = await fetchOrders(user.id);
    return orders;
  } catch (error) {
    console.error(error);
  }
}
```

즉, `async/await`를 이해하려면 먼저 Promise 상태와 에러 전파를 이해해야 합니다.

<br />

---

## 자주 발생하는 문제

### 1. `then` 안에서 Promise를 반환하지 않음

Promise 체인을 연결해야 하는데 값을 반환하지 않으면 다음 단계가 기대한 시점에 실행되지 않을 수 있습니다.

### 2. `catch`가 너무 뒤에만 있음

에러가 어디서 발생했는지 추적하기 어려워집니다. 단계별 실패 의미가 다르면 적절한 위치에서 구분해 처리하는 편이 낫습니다.

### 3. 순차 처리와 병렬 처리를 구분하지 않음

서로 의존하지 않는 작업인데도 `await`를 연달아 써서 불필요하게 느려지는 경우가 많습니다.

### 4. Promise를 이해하지 않고 `async/await`만 사용함

이 경우 에러 전파, 병렬 처리, 반환값 흐름에서 쉽게 혼란이 생깁니다.

<br />

---

## 점검 방법

비동기 코드를 볼 때는 다음을 먼저 확인하면 됩니다.

1. 이 작업은 순차 실행이 필요한가, 병렬 실행이 가능한가
2. 실패를 어디서 처리할 것인가
3. 각 단계가 값을 반환하는가, Promise를 반환하는가
4. `async/await`가 실제 흐름을 더 읽기 쉽게 만드는가

<br />

---

## 정리

Promise는 비동기 작업의 결과를 나중에 받을 수 있게 해주는 약속 객체입니다. 중요한 것은 문법보다 흐름입니다.

- 상태는 `pending -> fulfilled/rejected`로 한 번만 전이됩니다
- `then`, `catch`, `finally`로 흐름을 연결합니다
- `async/await`는 Promise를 더 읽기 쉽게 표현한 문법입니다

이 구조를 이해하면 JavaScript 비동기 코드를 볼 때 언제 체인을 써야 하고, 언제 병렬로 묶어야 하며, 어디서 에러를 잡아야 하는지 판단이 쉬워집니다.
