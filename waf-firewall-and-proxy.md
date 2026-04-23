`WAF`, `일반 방화벽`, `프록시`는 모두 “중간에서 트래픽을 본다”는 공통점이 있어서 자주 섞입니다. 하지만 실제 역할은 다릅니다.

<br />

---

## 한눈에 보기

| 항목 | 주로 보는 것 | 대표 목적 |
| --- | --- | --- |
| 일반 방화벽 | 네트워크/전송 계층 트래픽 | 허용/차단, 포트/프로토콜 통제 |
| WAF | HTTP(S) 웹 요청 | 웹 공격 방어, 애플리케이션 계층 보호 |
| Forward proxy | 클라이언트 대신 외부로 나감 | 익명화, 정책 통제, 대역폭 관리 |
| Reverse proxy | 서버 앞단에서 요청을 받음 | 로드 밸런싱, 캐싱, 인증, 보호 |

<br />

---

## 소개

이 세 가지를 구분할 때 핵심은 “어느 계층에서 무엇을 보고 무엇을 결정하는가”입니다.

AWS WAF 문서는 WAF가 HTTP(S) layer 7 트래픽을 검사하고 필터링한다고 설명합니다. 반면 MDN의 프록시 문서는 프록시를 클라이언트나 서버를 대신해 중간에서 요청을 중계하는 구성 요소로 설명합니다.

즉, 아주 단순화하면 아래처럼 생각할 수 있습니다.

- 일반 방화벽: 네트워크 연결 자체를 통제합니다
- WAF: 웹 요청 내용을 기준으로 필터링합니다
- 프록시: 요청 경로를 대신 받아 전달하면서 부가 기능을 수행합니다

<br />

---

## WAF는 무엇을 하는가

AWS 문서는 WAF를 web application firewall로 설명하며, HTTP(S) 요청을 필터링하고 모니터링해 일반적인 웹 취약점과 과도한 리소스 소비를 유발하는 요청을 막는 데 사용한다고 설명합니다.

예를 들면 아래와 같은 공격이 WAF의 대표 범위입니다.

- SQL injection
- XSS
- CSRF
- 파일 포함 공격
- 봇성 요청, 비정상 요청 패턴

또 AWS WAF는 web ACL과 rule을 통해 아래 같은 동작을 할 수 있다고 설명합니다.

- 허용
- 차단
- 카운트
- CAPTCHA / challenge

즉, WAF는 “웹 애플리케이션 앞단에서 HTTP(S) 요청을 규칙 기반으로 검사하는 계층”입니다.

<br />

---

## 일반 방화벽과 WAF의 차이

엄밀한 제품마다 차이는 있지만, 개념적으로는 아래처럼 구분하면 됩니다.

| 항목 | 일반 방화벽 | WAF |
| --- | --- | --- |
| 주 관심사 | 연결과 네트워크 경계 | HTTP(S) 요청과 웹 공격 |
| 보는 단위 | IP, 포트, 프로토콜 중심 | URL, 헤더, 쿼리 문자열, 본문 일부 등 |
| 적용 계층 | 네트워크/전송 계층 중심 | 애플리케이션 계층 |
| 대표 질문 | 이 연결을 허용할 것인가 | 이 웹 요청이 안전한가 |

WAF는 일반 방화벽을 대체한다기보다, 더 위 계층에서 추가 보호를 제공하는 도구로 보는 편이 맞습니다.

즉, 이 둘은 대체 관계보다 defense-in-depth 관계에 가깝습니다.

<br />

---

## 프록시는 무엇을 하는가

MDN은 프록시를 중간에서 요청을 대신 받아 전달하는 구성 요소로 설명합니다. 그리고 forward proxy와 reverse proxy를 구분합니다.

### Forward proxy

forward proxy는 클라이언트를 대신해 외부로 나갑니다.

대표 용도는 아래와 같습니다.

- 익명화
- 접근 정책 통제
- 대역폭 절감
- 외부 연결 경로 강제

### Reverse proxy

reverse proxy는 서버 앞단에서 요청을 받습니다. 대표 용도는 아래와 같습니다.

- 로드 밸런싱
- 캐싱
- 인증
- 보호

즉, reverse proxy는 웹 인프라에서 매우 흔한 서버 측 진입점입니다.

<br />

---

## 프록시와 WAF는 어떻게 겹치고 어떻게 다른가

실무에서 가장 많이 헷갈리는 조합이 reverse proxy와 WAF입니다.

| 질문 | reverse proxy | WAF |
| --- | --- | --- |
| 요청을 먼저 받는가 | 그렇습니다 | 보통 reverse proxy나 LB와 함께 앞단에서 동작합니다 |
| 로드 밸런싱을 하는가 | 자주 합니다 | 핵심 목적은 아닙니다 |
| 캐싱을 하는가 | 자주 합니다 | 핵심 목적은 아닙니다 |
| 악성 웹 요청을 규칙 기반으로 거르는가 | 일부 보조 기능은 가능하지만 본질은 아님 | 핵심 목적입니다 |

즉, 아래처럼 이해하면 좋습니다.

- reverse proxy: 요청을 받고 분산하고 최적화하는 앞단
- WAF: 그 요청이 애플리케이션에 들어가도 되는지 검사하는 보안 앞단

<br />

---

## HTTPS와 프록시

HTTPS 환경에서 `CONNECT`를 이용한 HTTP 터널링이 등장할 수 있습니다. 이 점이 중요한 이유는 프록시가 HTTPS 경로에 들어오면 단순한 중계 이상이 될 수 있기 때문입니다.

실무적으로는 아래 정도로 이해하면 충분합니다.

- forward proxy 환경에서는 TLS 목적지로 가기 위해 터널링이 필요할 수 있습니다
- reverse proxy는 TLS 종료 지점이 될 수 있습니다
- 그 뒤 WAF가 HTTP(S) 요청을 검사하는 구조가 흔합니다

즉, 프록시와 WAF는 둘 다 웹 경로 앞단에 있지만, 맡는 책임이 다릅니다.

<br />

---

## 자주 발생하는 문제

### 1. WAF를 일반 방화벽 대체물처럼 이해함

WAF는 웹 요청 계층을 보고, 일반 방화벽은 네트워크 연결 계층을 보는 경우가 많습니다.

### 2. reverse proxy와 WAF를 같은 것으로 봄

reverse proxy는 요청을 받는 인프라 계층이고, WAF는 그 요청을 필터링하는 보안 계층입니다.

### 3. 프록시를 단순 중계기로만 봄

실제로는 캐싱, 인증, 로드 밸런싱, 보안 헤더 처리 등 많은 역할을 맡습니다.

### 4. WAF만 두면 애플리케이션 보안이 끝난다고 생각함

WAF는 보조 보호 계층이지, 애플리케이션 자체의 인증/인가/입력 검증을 대체하지 않습니다.

<br />

---

## 점검 질문

1. 지금 필요한 것은 네트워크 연결 통제인가, 웹 요청 필터링인가
2. reverse proxy가 이미 맡고 있는 역할은 무엇인가
3. WAF를 어디에 붙일 것인가
4. HTTPS 종료 지점이 어디인지 알고 있는가
5. WAF, proxy, 애플리케이션 보안의 책임 경계를 분리했는가

<br />

---

## 정리

`WAF`, `일반 방화벽`, `프록시`는 모두 앞단 트래픽과 관련 있지만 역할이 다릅니다.

- 일반 방화벽은 연결과 네트워크 경계를 통제합니다
- WAF는 HTTP(S) 요청을 검사해 웹 공격을 막습니다
- forward proxy는 클라이언트를 대신해 외부로 나갑니다
- reverse proxy는 서버 앞단에서 요청을 받고 분산·캐싱·보호를 담당합니다

즉, 이 셋은 같은 계층의 동의어가 아니라, 서로 다른 문제를 푸는 앞단 구성 요소입니다.

<br />

---

## 참고자료

- [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)
- [How AWS WAF works](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works.html)
- [Guidelines for Implementing AWS WAF](https://docs.aws.amazon.com/ko_kr/whitepapers/latest/guidelines-for-implementing-aws-waf/guidelines-for-implementing-aws-waf.html)
- [MDN Proxy servers and tunneling](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Proxy_servers_and_tunneling)
