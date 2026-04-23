Gradle 의존성 설정은 단순히 “빌드가 되게 만드는 문법”이 아니라, 어떤 의존성이 어느 클래스패스에 들어갈지를 명확히 나누는 설계 도구입니다.

<br />

---

## 한눈에 보기

| 설정 | main compile | main runtime | test compile/runtime | 소비자에게 노출 |
| --- | --- | --- | --- | --- |
| `implementation` | 포함 | 포함 | 테스트도 사용 가능 | 아니오 |
| `api` | 포함 | 포함 | 테스트도 사용 가능 | 예 |
| `compileOnly` | 포함 | 미포함 | 필요 시 별도 선언 | 아니오 |
| `runtimeOnly` | 미포함 | 포함 | 테스트 runtime에도 영향 가능 | 아니오 |
| `testImplementation` | 미포함 | 미포함 | 테스트 compile/runtime 포함 | 아니오 |
| `testRuntimeOnly` | 미포함 | 미포함 | 테스트 runtime만 포함 | 아니오 |
| `annotationProcessor` | annotation processing classpath | 미포함 | 별도 test processor 설정 필요 | 아니오 |

<br />

---

## 소개

Gradle 공식 문서는 의존성을 configuration bucket으로 나누고, 각 bucket이 어떤 시점과 어떤 클래스패스에서 쓰이는지 관리한다고 설명합니다.

즉, 질문은 이것입니다.

- 이 라이브러리가 컴파일에 필요한가
- 런타임에만 필요한가
- 테스트에서만 필요한가
- 외부 모듈에 API로 노출되어야 하는가
- 코드 생성용 프로세서인가

이걸 제대로 나누면 classpath가 더 정확해지고, 불필요한 전파를 줄일 수 있습니다.

<br />

---

## `implementation`

`implementation`은 가장 일반적인 기본값입니다.

- main 컴파일에 포함됩니다
- main 런타임에도 포함됩니다
- 하지만 외부 소비자에게 API로 노출되지는 않습니다

그래서 애플리케이션 내부 구현 의존성은 대부분 여기로 갑니다.

예:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
}
```

<br />

---

## `api`

`api`는 `java-library` 플러그인에서 특히 중요합니다.

즉, 라이브러리를 만드는 쪽에서 아래 조건이면 `api`를 검토합니다.

- 우리 라이브러리의 public 타입이 그 의존성 타입을 직접 노출합니다

반대로 애플리케이션 프로젝트에서는 `api`보다 `implementation`이 더 일반적입니다.

<br />

---

## `compileOnly`

`compileOnly`는 컴파일 시에만 필요하고 런타임에는 필요하지 않은 의존성입니다.

예:

- Servlet API
- Lombok annotation

즉, 코드에서는 타입을 참조하지만 실제 실행 산출물에 포함할 필요가 없는 의존성입니다.

<br />

---

## `runtimeOnly`

`runtimeOnly`는 컴파일에는 필요 없고 실행 시점에만 필요한 의존성입니다.

대표 예는 아래입니다.

- JDBC 드라이버
- 특정 런타임 구현체

즉, 코드에서 직접 타입을 참조하면 안 됩니다. 참조하면 컴파일 에러가 납니다.

```kotlin
dependencies {
    runtimeOnly("com.mysql:mysql-connector-j")
}
```

<br />

---

## `testImplementation`, `testRuntimeOnly`

테스트 전용 의존성은 test source set 기준으로 분리합니다.

- `testImplementation`: 테스트 코드 컴파일/실행에 필요
- `testRuntimeOnly`: 테스트 실행 시에만 필요

대표 예:

- JUnit
- Mockito
- Testcontainers

즉, 테스트 도구를 production classpath에 섞지 않게 해 주는 설정입니다.

<br />

---

## `annotationProcessor`

Gradle 공식 문서는 `annotationProcessor`를 컴파일 단계의 annotation processor classpath에 올리는 bucket으로 설명합니다.

예:

- Lombok
- MapStruct
- QueryDSL APT

```kotlin
dependencies {
    compileOnly("org.projectlombok:lombok:1.18.38")
    annotationProcessor("org.projectlombok:lombok:1.18.38")
}
```

중요한 점은 이 의존성이 런타임에 필요한 것이 아니라는 점입니다. 즉, 코드 생성이나 메타데이터 처리용이지, 애플리케이션 실행 의존성이 아닙니다.

<br />

---

## 자주 헷갈리는 포인트

### 1. `implementation` vs `api`

애플리케이션이면 대부분 `implementation`입니다. `api`는 라이브러리 공개 타입을 외부에 노출할 때만 의미가 큽니다.

### 2. `runtimeOnly`인데 코드에서 직접 참조함

이 경우 컴파일이 되지 않습니다. 드라이버나 구현체처럼 런타임에만 필요한 의존성에 써야 합니다.

### 3. `annotationProcessor`를 런타임 의존성처럼 생각함

processor는 컴파일 시점 도구입니다. 런타임 포함과는 별개입니다.

### 4. `compileOnly` 하나만 넣고 processor를 빠뜨림

Lombok, QueryDSL 같은 도구는 `compileOnly`와 `annotationProcessor`를 함께 쓰는 경우가 많습니다.

<br />

---

## 점검 질문

1. 이 의존성은 컴파일에 필요한가, 런타임에만 필요한가
2. 외부 소비자에게 이 타입이 공개되는가
3. 테스트에서만 쓰는가
4. 코드 생성용 processor인가
5. production classpath와 test classpath를 섞고 있지는 않은가

<br />

---

## 정리

Gradle 의존성 설정은 클래스패스 경계를 나누는 도구입니다.

- `implementation`: 내부 구현 기본값
- `api`: 공개 API 노출용
- `compileOnly`: 컴파일 전용
- `runtimeOnly`: 런타임 전용
- `testImplementation`: 테스트 전용
- `annotationProcessor`: 컴파일 시 코드 생성 도구

즉, 설정 이름을 외우는 것보다 “이 의존성이 어느 클래스패스에 들어가야 하는가”를 먼저 묻는 편이 더 정확합니다.

<br />

---

## 참고자료

- [Dependency Configurations - Gradle User Manual](https://docs.gradle.org/current/userguide/dependency_configurations.html)
- [The Java Library Plugin - Gradle User Manual](https://docs.gradle.org/current/userguide/java_library_plugin.html)
- [Building Java Projects - Gradle User Manual](https://docs.gradle.org/current/userguide/building_java_projects.html)
