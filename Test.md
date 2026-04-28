# 테스트 코드 전략: 커버리지에서 신뢰로

## 1. 도입

테스트 코드를 작성하는 일은 분명 비용이 큽니다.

하지만 테스트는 비용이 아니라, **변경 비용을 낮추는 투자**입니다.

이 세션에서는 “테스트가 중요하다”는 당연한 이야기를 반복하지 않습니다.

대신, 우리가 실제 프로젝트에서 겪었던 시행착오와 개선 과정을 통해

**어떤 테스트를, 어디에, 왜 작성해야 하는지**를 이야기합니다.

---

## 2. 내가 실패했던 방식: “모든 시나리오를 통합 테스트로”

이전에 저는 강의 플랫폼 서비스에 첫 합류하게 되었을때 커뮤니티 도메인을 맡아 개발했습니다.

영상 첨부, 이미지 개수 제한, 권한, 상태 변경 등 조건이 많았고,

처음에는 “시나리오를 다 쓰면 품질이 올라간다”고 믿었습니다.

그래서 거의 모든 케이스를 통합 테스트로 작성했습니다.

결과는 다음과 같았습니다.

1. 하나의 서비스 테스트 파일이 5천 줄을 넘었다.
2. 다른 레이어에서 이미 검증한 내용을 중복 검증했다.
3. 테스트 실행이 느려져 자주 돌리지 않게 되었다.
4. 중요한 테스트 의도가 긴 코드에 묻혔다.
5. 결국 테스트 작성 자체가 부담이 되었다.

여기서 얻은 결론은 단순했습니다.

**테스트가 많다고 좋은 것이 아니다.
역할이 분리된 테스트가 좋은 테스트다.**

코드 예시 - 잘못된 패턴(과거 스타일):

```java
// 하나의 테스트가 너무 많은 시나리오를 동시에 검증하는 반패턴 예시
@Test
void signup_all_cases_in_one_test() {
    // 정상 회원가입, 중복 이메일, 중복 닉네임, 이미지 유효성, 권한 검증...
    // 모든 분기를 한 메서드에서 검증하면:
    // 1) 실패 원인 파악이 어려워지고
    // 2) 변경 시 테스트 유지보수 비용이 폭증한다.
}
```

---

## 3. 이번 세션의 핵심 관점

이번 세션의 핵심 메시지는 하나의 원칙이 아니라, 서로 연결된 3가지 전략입니다.

1. **레이어 책임 분리**: 무엇을 어디서 검증할지 명확히 나눈다.
2. **테스트 자산 표준화**: Test Double과 Fixture를 표준화해 유지보수성을 확보한다.
3. **빠른 실행 루프**: 태그 분리와 실행 전략으로 테스트를 자주 돌릴 수 있게 만든다.

이 3가지 전략이 함께 돌아갈 때, 테스트는 “많은 코드”가 아니라 “신뢰 가능한 시스템”이 됩니다.

### 3.1 좋은 테스트 코드의 3가지 가치

제가 생각하는 좋은 테스트 코드는 아래 3가지를 만족합니다.

1. **신뢰성**: 실패하면 진짜 문제를 알려준다.
2. **유지보수성**: 요구사항 변경 시 수정 포인트가 명확하다.
3. **속도**: 개발 루프 안에서 자주 실행할 수 있다.

---

## 4. 레이어별 책임 분리 전략

우리는 MVC/Clean 구조에서 레이어 책임을 기준으로 테스트를 나눴습니다.

### 4.1 Domain

도메인 테스트는 **계약 테스트**입니다.

엔티티와 도메인 서비스가 지켜야 할 정책, 불변식, 상태 전이를 검증합니다.

이 레이어의 원칙은 명확합니다.

1. 외부 의존성을 최소화한다.
2. 요구사항 문서와 1:1로 대응되는 테스트를 작성한다.
3. 테스트 변경은 곧 도메인 계약 변경이라는 인식을 가진다.

즉, 도메인 테스트는 “버그 탐지”를 넘어 “정책 문서” 역할을 합니다.

코드 예시 - 좋은 예시(우리 코드, MemberTest):

```java
@Test
@DisplayName("create 시 필수값이 없으면 예외가 발생한다")
void create_requiresMandatoryFields() {
    assertThatThrownBy(() -> Member.create("", "pass", "nick"))
            .isInstanceOf(IllegalArgumentException.class);
    assertThatThrownBy(() -> Member.create("user@test.com", "", "nick"))
            .isInstanceOf(IllegalArgumentException.class);
}
```

코드 예시 - 잘못된 예시(반패턴):

```java
// 도메인 규칙 검증에 불필요하게 스프링 컨텍스트와 DB를 띄우는 경우
@SpringBootTest
class MemberDomainRuleSlowTest {
    @Test
    void nickname_length_rule() {
        Member member = Member.create("u@test.com", "pw", "nick");
        member.changeNickname("01234567890");
    }
}
```

### 4.2 Usecase(Service)

유스케이스 레이어는 오케스트레이션을 담당합니다.

여기서는 다음을 검증합니다.

1. 정상 플로우 조합이 올바른가
2. 예외 분기와 에러 코드가 정확한가
3. 의미 있는 부작용이 발생하는가

핵심은 내부 구현 상세가 아니라 **비즈니스 결과**입니다.

코드 예시 - 좋은 예시 1(우리 코드, 유스케이스 통합):

```java
@SpringBootTest
@ActiveProfiles("test")
@Import(RedisMockConfig.class)
class OAuthLoginServiceTest {
    @Autowired OAuthLoginService oAuthLoginService;
    @Autowired MemberRepository memberRepository;

    @Test
    void loadUser_newUser_createsMemberAndOAuthMember() {
        OAuth2User result = oAuthLoginService.loadUser(userRequest);
        assertThat(memberRepository.count()).isEqualTo(1);
    }
}
```

코드 예시 - 좋은 예시 2(우리 코드, 단위 모듈 서비스):

```java
@UnitTest
class AuthValidatorTest {
    @Mock MemberRepository memberRepository;
    @InjectMocks AuthValidator authValidator;

    @Test
    void validateSignup_whenEmailDuplicate_throwsException() {
        given(memberRepository.existsByEmail(SignupRequestFixture.DEFAULT_EMAIL)).willReturn(true);
        assertThatThrownBy(() -> authValidator.validateSignup(SignupRequestFixture.createRequest()))
                .isInstanceOf(BusinessException.class);
    }
}
```

코드 예시 - 잘못된 예시(반패턴):

```java
// 오케스트레이션 서비스를 전부 Mock으로만 검증하면
// 실제 트랜잭션/빈 연결/설정 문제를 놓치기 쉽다.
@UnitTest
class SignupUsecaseOverMockedTest {
    @Mock ARepository a;
    @Mock BRepository b;
    @Mock CService c;
    @InjectMocks SignupFacade facade;
}
```

### 4.3 Persistence(Repository)

리포지토리 테스트는 쿼리 경계입니다.

“쿼리가 의도한 결과를 내는가”에 집중합니다.

특히 다음 케이스에서 가치가 큽니다.

1. QueryDSL/Native SQL 의존이 높은 경우
2. 조인/집계/페이징이 복잡한 경우
3. 매핑/soft delete/cascade 같은 DB 경계가 중요한 경우

주의할 점은, 이 레이어에서 서비스 정책까지 검증하려고 하면 안 된다는 것입니다.

코드 예시 - 좋은 예시(우리 코드, PostRepositoryTest):

```java
@RepositoryJpaTest
@Transactional
class PostRepositoryTest {
    @Autowired PostRepository postRepository;

    @Test
    void incrementLikeCount() {
        Post post = postRepository.save(PostFixture.create(member));
        int updated = postRepository.incrementLikeCount(post.getId());
        postRepository.flush();
        assertThat(updated).isEqualTo(1);
        assertThat(postRepository.findById(post.getId()).orElseThrow().getLikeCount()).isEqualTo(1L);
    }
}
```

코드 예시 - 잘못된 예시(반패턴):

```java
// 리포지토리 테스트에서 비즈니스 정책/HTTP 응답까지 검증하려는 경우
@RepositoryJpaTest
class PostRepositoryOverScopeTest {
    @Test
    void should_return_403_when_not_owner() {
        // 소유권 정책, 예외 매핑(HTTP)은 Repository 경계가 아님
    }
}
```

### 4.4 Presentation(Controller/MVC)

컨트롤러 테스트는 프론트엔드-백엔드 계약 검증입니다.

1. 요청 바인딩/Validation
2. 예외 매핑과 상태 코드
3. 응답 DTO 구조와 직렬화 규칙
4. Spring MVC 체인 동작

이 레이어는 API 문서의 실행 가능한 버전입니다.

코드 예시 - 좋은 예시(우리 코드, PostControllerTest):

```java
@ControllerWebMvcTest(PostController.class)
class PostControllerTest {
    @MockitoBean PostService postService;

    @Test
    void createPost_withoutTitle_returns400() throws Exception {
        PostCreateRequest request = PostRequestFixture.createRequestWithoutTitle();

        mockMvc.perform(post("/api/v1/posts")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.success").value(false));
    }
}
```

코드 예시 - 잘못된 예시(실제로 겪은 설정 이슈):

```java
// 슬라이스 테스트에서 필터를 켠 채 인증/CSRF 세팅을 생략하면
// 컨트롤러 진입 전에 403/302가 발생해 계약 테스트가 깨질 수 있다.
@WebMvcTest
@AutoConfigureMockMvc // <- addFilters=false 없이 사용
class PostControllerTest {
    @Test
    void createPost() throws Exception {
        mockMvc.perform(post("/api/v1/posts")) // csrf()/인증 없음
                .andExpect(status().isCreated()); // 실제: 403
    }
}
```

### 4.5 Integration

통합 테스트는 “핵심 사용자 플로우”를 검증합니다.

여기서는 모든 분기를 다루지 않습니다.

1. 실제 컨텍스트에서 흐름이 끝까지 도는가
2. DB 상태 변화가 기대와 일치하는가
3. 보안/필터/트랜잭션 경계가 깨지지 않는가

핵심 시나리오를 적지만 강하게 가져가는 것이 중요합니다.

코드 예시 - 좋은 예시(우리 코드, PostIntegrationTest):

```java
@IntegrationTest
@Transactional
class PostIntegrationTest {
    @Test
    void createPost_returnsCreated_integration() throws Exception {
        PostCreateRequest request = PostRequestFixture.createRequest();

        mockMvc.perform(post("/api/v1/posts")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isCreated());

        Assertions.assertThat(postRepository.count()).isEqualTo(2);
    }
}
```

코드 예시 - 잘못된 예시(반패턴):

```java
// 통합 테스트 하나에서 정상/실패/권한/검증/정렬/페이징 모든 분기를 다 검증
// -> 테스트 시간이 길어지고 실패 원인 분리가 어려워진다.
@IntegrationTest
class PostEverythingIntegrationTest { }
```

---

## 5. 테스트 더블 표준화 전략

테스트 더블의 우선순위는 아래와 같습니다.

1. 실제 객체
2. Fake/Stub
3. Mock
4. Spy(최후 수단)

우리 프로젝트에서는 외부 의존성에 대해 Fake를 적극 활용했습니다.

1. 이미지 스토리지: `FakeImageStorageService`
2. Redis 대체: `FakeRedisService`
3. OAuth 공급자 대체: `FakeOAuth2Provider`

또한 `@TestConfiguration + @Primary`로 테스트 빈을 주입해

컨텍스트를 안정적으로 유지했습니다.

정리하면:

- 외부 시스템은 Fake로 대체한다.
- 내부 협력자는 필요한 곳만 Stub/Mock한다.
- `verify`는 “호출 자체가 비즈니스 규칙인 경우”에만 사용한다.

코드 예시 - 좋은 예시(우리 코드, @TestConfiguration + Mock/Fake):

```java
@TestConfiguration
public class TestSecurityConfig {
    @Bean @Primary
    public JwtTokenProvider jwtTokenProvider() {
        return Mockito.mock(JwtTokenProvider.class);
    }
}

@TestConfiguration
public class ImageStorageMockConfig {
    @Bean @Primary
    public ImageStorageService testImageStorageService() {
        return new FakeImageStorageService();
    }
}
```

코드 예시 - 잘못된 예시(반패턴):

```java
// 통합 테스트에 MockitoBean을 과도하게 주입하면
// 사실상 통합 테스트가 아니라 조립된 단위 테스트가 된다.
@SpringBootTest
class OverMockedIntegrationTest {
    @MockitoBean AService a;
    @MockitoBean BService b;
    @MockitoBean CRepository c;
}
```

---

## 6. 속도 최적화: Application Context 수를 줄인다

우리의 속도 개선은 “테스트 개수 줄이기”가 아니라,

**Spring Test Context Cache를 깨뜨리는 요소를 줄이는 작업**이었습니다.

### 6.1 문제 인식

`@MockBean`/`@MockitoBean` 조합이 테스트 클래스마다 달라지면서

서로 다른 `ApplicationContext`가 대량으로 생성되었습니다.

- 초기 컨텍스트 수: **26개**
- 체감 문제: 컨텍스트 부팅 시간이 누적되어 테스트 전체가 느려짐

### 6.2 개선 전략

1. `@TestConfiguration + @Primary`로 공통 Mock/Fake 빈을 통합
2. 외부 의존성은 Fake로 우선 치환 (`FakeImageStorageService`, `FakeRedisService`)
3. `@TestConfiguration`으로 풀기 어려운 경우는
**추상 테스트 베이스 클래스(Abstract Test Base Class)**로 공통 `@MockitoBean` 선언을 모아 재사용

요청하신 “abstract로 MockBean 정의”의 정식 명칭은 보통 아래처럼 부릅니다.

- **추상 테스트 베이스 클래스 패턴**
- 또는 **공통 테스트 슈퍼클래스 패턴**

### 6.3 결과

- 컨텍스트 수: **26 → 5**
- 전체 실행 시간: **4분 21초 → 2분 49초**
- 개선 폭: **1분 32초 단축(약 35%)**

코드 예시 - 좋은 예시(우리 코드, 공통 Mock/Fake 빈 통합):

```java
@TestConfiguration
public class TestSecurityConfig {
    @Bean @Primary
    public JwtTokenProvider jwtTokenProvider() {
        return Mockito.mock(JwtTokenProvider.class);
    }
}

@TestConfiguration
public class ImageStorageMockConfig {
    @Bean @Primary
    public ImageStorageService testImageStorageService() {
        return new FakeImageStorageService();
    }
}
```

코드 예시 - 좋은 예시(우리 코드, 태그 분리로 실행 속도 관리):

```groovy
tasks.register('unitTest', Test) {
    useJUnitPlatform { includeTags 'unit' }
}

tasks.register('integrationTest', Test) {
    useJUnitPlatform { includeTags 'integration' }
}
```

코드 예시 - 잘못된 예시(반패턴):

```java
// 테스트 클래스마다 서로 다른 @MockitoBean 조합을 만들면
// 컨텍스트 캐시 히트율이 떨어져 ApplicationContext가 계속 새로 뜬다.
@ControllerWebMvcTest(PostController.class)
class ATest { @MockitoBean A a; @MockitoBean B b; }

@ControllerWebMvcTest(PostController.class)
class BTest { @MockitoBean A a; @MockitoBean C c; }
```

---

## 7. Test Fixture 표준화 전략

테스트가 커질수록 Given 절이 가장 먼저 무너집니다.

그래서 Fixture를 표준화했습니다.

1. 반복 생성 데이터는 Fixture로 통합
2. DTO/엔티티 변경 시 수정 포인트를 한 곳으로 집중
3. 컴파일 단계에서 변경 영향 확인 가능
4. 멀티 모듈에서는 `java-test-fixtures`로 공유

효과는 분명했습니다.

- 테스트 본문이 시나리오 중심으로 읽힌다.
- 필드 추가/변경 시 대량 수정이 줄어든다.
- 테스트 작성 진입 장벽이 낮아진다.

코드 예시 - 좋은 예시(우리 코드, Fixture 정의/사용):

```java
public final class PostRequestFixture {
    public static PostCreateRequest createRequest() {
        return new PostCreateRequest(PostFixture.DEFAULT_TITLE, PostFixture.DEFAULT_CONTENT, null, null, null, null, null, null, null, null);
    }
    public static PostCreateRequest createRequestWithoutTitle() {
        return new PostCreateRequest(null, PostFixture.DEFAULT_CONTENT, null, null, null, null, null, null, null, null);
    }
}
```

```java
PostCreateRequest request = PostRequestFixture.createRequestWithoutTitle();
mockMvc.perform(post("/api/v1/posts")
        .contentType(MediaType.APPLICATION_JSON)
        .content(objectMapper.writeValueAsString(request)))
    .andExpect(status().isBadRequest());
```

코드 예시 - 잘못된 예시(반패턴):

```java
// 테스트마다 요청 객체를 직접 하드코딩하면 필드 변경 시 연쇄 수정이 발생
PostCreateRequest request = new PostCreateRequest(
    "제목", "내용", null, null, null, null, null, null, null, null
);
```

---

## 8. 우리의 테스트 철학 정리

핵심 판단:

1. 파사드/오케스트레이션 서비스는 통합 테스트 중심
2. 순수 모듈(Validator, Policy, 계산/변환 서비스)은 단위 테스트 중심
3. 통합 테스트는 사용자 시나리오 기반으로 핵심 플로우만

이 방식의 장점:

1. 실제 빈 연결/트랜잭션/설정 문제를 빨리 잡음
2. 테스트가 비즈니스 언어(시나리오)로 읽힘
3. 불필요한 Mock 남용이 줄어듦
4. 요청-결과 중심 검증으로 구현 종속성이 낮고 리팩터링 내성이 높아짐

주의할 점:

1. Usecase 통합 테스트가 비대해지면 느려지고 원인 파악이 어려워짐
2. Controller 계약(Validation, 직렬화, 상태코드) 테스트를 완전히 빼면 API 회귀를 놓칠 수 있음

권장 가드레일:

1. 통합 테스트는 “핵심 시나리오 + 고위험 실패 케이스”만
2. Controller는 얇은 계약 테스트 최소 세트 유지
3. 도메인 정책/검증 규칙은 단위 테스트로 촘촘히 유지
4. 테스트 태그 분리(`unit`, `usecase-integration`)로 실행 속도 관리

정리하면, 지금 철학은 매우 타당하고, Controller 계약 테스트 최소 세트만 보완하면 더 견고합니다.

---

## 9. 결론

테스트 전략의 핵심은 한 문장으로 정리됩니다.

**“레이어 책임을 분리하고, 테스트 자산을 표준화하고, 빠른 실행 루프를 유지해 테스트를 신뢰 가능한 시스템으로 만든다.”**

우리가 바꾼 것은 테스트 코드의 양이 아니라 구조였습니다.

그 결과 테스트는 다음 역할을 하게 되었습니다.

1. 버그를 잡는 장치
2. 리팩터링을 지지하는 안전망
3. 팀의 설계 의도를 공유하는 문서

---

## 10. 세션 마무리 멘트

오늘 이야기의 목적은 테스트를 더 많이 쓰자는 것이 아닙니다.

테스트를 **믿을 수 있게** 쓰자는 것입니다.

다음 스프린트에서 바로 시작할 수 있는 액션은 3가지입니다.

1. 레이어별 테스트 책임을 팀 컨벤션으로 고정하기
2. 외부 의존성을 Fake/TestConfiguration으로 정리하기
3. Fixture를 표준화해 Given 비용을 낮추기