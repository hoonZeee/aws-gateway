# AWS API Gateway 실습

## AWS API Gateway란?

클라이언트와 백엔드 서버 사이에 위치하는 관리형 API 프록시 서비스

클라이언트는 백엔드 서버에 직접 접근하지 않고 API Gateway를 통해서만 요청을 보낸다.

```
Client → API Gateway → Backend (EC2, Lambda 등)
```

주요 기능
- **인증/인가** : 요청 헤더, API Key 등으로 접근 제어
- **Rate Limit** : 초당 요청 수 제한, 초과 시 429 반환
- **라우팅** : URL 경로별로 다른 백엔드로 트래픽 분산

---

## 프로젝트 목적

AWS API Gateway를 직접 구성하고, 실제 트래픽 흐름을 검증하는 실습 프로젝트.

### 목표
- **인증** : API Gateway를 통한 요청만 허용하고, EC2 직접 접근은 차단
- **Rate Limit** : API Gateway Usage Plan으로 초당 요청 수를 제어

```
Client → API Gateway → EC2 (Spring Boot)   ✅ 정상
Client → EC2 직접 IP:Port 접근             ❌ 403 차단
```

---

## 기술 스택

- Java 21 / Spring Boot 3.5
- Spring Security, Spring Web, Actuator
- Docker / Docker Compose
- AWS EC2, AWS API Gateway (REST API)

---

## 백엔드 구조

API Gateway 학습이 메인 목적이라 백엔드는 최소한으로만 구성했다.

```
src/main/java/com/example/gateway/
├── controller/
│   ├── HealthController.java   → GET /health
│   └── ApiController.java      → GET /api/hello, GET /api/info
└── security/
    ├── GatewayAuthFilter.java  → X-Gateway-Secret 헤더 검증 필터
    └── SecurityConfig.java     → Spring Security 설정
```

---

## 핵심 구현

### 인증 흐름

API Gateway가 EC2로 요청을 보낼 때 `X-Gateway-Secret` 헤더를 자동으로 심어준다.
Spring Boot는 이 헤더가 있는지, 값이 맞는지만 검증한다.

**GatewayAuthFilter.java**
```java
String secret = request.getHeader("X-Gateway-Secret");

if (!gatewaySecret.equals(secret)) {
    response.setStatus(HttpServletResponse.SC_FORBIDDEN); // 403
    return;
}
```

헤더가 없거나 값이 틀리면 즉시 403을 반환하고 필터 체인을 종료한다.
EC2에 직접 접근하면 헤더가 없으니 무조건 막힌다.

**SecurityConfig.java**

Spring Security 기본 설정이 모든 요청에 인증을 요구하기 때문에, `anyRequest().permitAll()`로 간섭을 끄고 인증 판단을 전적으로 `GatewayAuthFilter`에 위임한다.

```java
http
    .csrf(AbstractHttpConfigurer::disable)
    .authorizeHttpRequests(auth -> auth.anyRequest().permitAll());
```

### 시크릿 값 관리

`application.yml`에서 환경변수로 주입받는다. 없으면 로컬 개발용 기본값을 사용한다.

```yaml
gateway:
  secret: ${GATEWAY_SECRET:local-dev-secret}
```

EC2에서는 `.env` 파일로 실제 값을 주입한다.

```
GATEWAY_SECRET=gateway-jihoon-secret
```

---

## EC2에 서버 빌드 완료

#### AWS Gateway 리소스 생성 

리소스 생성 과정

API Gateway는 URL 경로를 리소르로 관리한다.
```text
 / (루트)        
  ├── /health         ← 리소스 1                                                                                                                                                                                 
  ├── /api            ← 리소스 2                                                                                                                                                                                 
  │   ├── /api/hello  ← 리소스 3
  │   └── /api/info   ← 리소스 4
```
![리소스생성](images/리소스생성.png)

이런식으로 개별적으로 리소스를 만들게되면 모든 경로를 다 설정해줘야하니, 프록시 리소스로 생성
- 프록시 리소스 {proxy+} : "어떤 경로든 다 받겠다."
  - 라우팅 세분화가 필요할 경우 별도의 리소스 관리가 필요해 보인다.
- {proxy+}
  - "+" : 필수 문법. "슬래시 포함 모든 경로를 캡처"하는 greedy 매칭 기호

![통합편집](images/통합편집.png)

프록시 리소스를 생성하게 되면 Request에 대한 통한 편집을 진행해야한다.
* Http 메서드에 관한 프록시 설정
* 응답 전송 모드
  * 버퍼됨
    * EC2가 응답을 다 만들면 → API Gateway가 통째로 받아서 → 클라이언트에 한 번에 전송
  * 스트림
    * EC2가 데이터 만드는 즉시 → API Gateway 거치지 않고 → 클라이언트에 실시간 전송
  * 영상 스트리밍, 대용량 파일 다운로드 같은 경우 스트림을 쓰면 유리할듯 하다.
* 콘텐츠 처리 (요청/응답 본문을 바이너리로 변환을 할지)
  * 패스스루
    * 본문 건드리지 않고 그대로 전달
  * 바이너리 변환
    * 텍스트를 Base64 인코딩해서 전달
  * 텍스트 변환
    * Base64 디코딩해서 전달
* 통합 시간 초과
  * 타임 아웃 (ms)
  * API Gateway가 EC2 응답을 기다리는 최대 시간
* 요청 본문 패스 스루
  * 매핑 템플릿이 없는 Content-Type 요청이 들어왔을 때 처리 방식
    * 패스 스루 : 매핑 템플릿 없이도 그냥 통과
    * Never: 매핑 템플릿 없으면 415 에러 반환
    * 콘텐츠 처리가 패스스루면 사실상 영향 없음

#### Url 경로 파라미터

![Url 경로 파라미터](images/경로파라미터.png)

- 클라이언트 경로의 값을 EC2 요청 경로에 매핑
  - ex. 클라이언트가 /users/123 요청 -> 123을 EC2에 전달
  - 리소스를 별개로 설정할때만 필요함.
    - 이걸 설정하지 않으면 123 파라미터를 클라이언트가 넘겨도 EC2에 도달하지 못함

#### Url 쿼리 문자열 파라미터
- Url 경로와 비슷하게 경로대신 문자열 파라미터를 리소스 별로 넘겨야 할때 설정
  - ex. ?version=1 과같은 파라미터

#### Url 요청 헤더 파라미터
- 헤더를 추가하거나 매핑
  - 서버에서 설정한 X-Gateway-Secret 헤더를 추가하면 API Gateway가 Ec2로 요청을 보낼 때 자동으로 심어준다.
  - 이름(.env참조) : X-Gateway-Secret
  - 매핑 위치 : 'gateway-jihoon-secret'
    - ' - ' 로 감싸야함. "변수가 아니라 고정 문자열로 인식하기 위함"
    - 캐시 체크를 하면 헤더 값이 같은 요청끼리 같은 캐시를 공유한다고함 (유료 옵션)

### API 배포

![API배포](images/API배포.png)

- 생성한 리소스를 API 배포를 통해 URL 을 발급받을 수 있다.

#### 검증

EC2 직접 접근은 막히고, API Gateway 통하면 정상 응답 오는지 확인

![gateway검증](images/gateway검증.png)

```bash
# EC2 직접 접근 → 403
curl http://3.107.183.53:8080/health

# API Gateway 통해서 → 200
curl https://1le7zur628.execute-api.ap-southeast-2.amazonaws.com/dev/health

```

#### 로컬에서 테스트할때 gateway를 끄는법.


### API Rate Limit 설정

#### 왜 필요한가

백엔드 서버는 처리할 수 있는 요청 수에 한계가 있다. 특정 클라이언트가 짧은 시간에 과도한 요청을 보내면 서버 자원이 고갈되고, 다른 정상 사용자까지 영향을 받는다.

예를 들어 이런 상황에서 Rate Limit이 필요하다.
- 크롤러나 봇이 API를 무한 호출하는 경우
- 특정 사용자가 버그나 의도적으로 반복 요청을 쏟아내는 경우
- 파트너사별로 호출 한도를 다르게 가져가야 하는 경우

API Gateway의 Usage Plan을 쓰면 애플리케이션 코드 수정 없이 Gateway 레벨에서 제어할 수 있다.

---

#### 설정 방식

**API Key 발급**

Rate Limit은 IP 기반이 아니라 **API Key 기반**으로 동작한다. 클라이언트는 요청 헤더에 API Key를 담아서 보내야 하고, Key가 없으면 요청 자체가 막힌다.

```
x-api-key: 발급받은키값
```

Key를 사용자별, 서비스별, 파트너사별로 다르게 발급하면 각각 다른 한도를 적용할 수 있다.

**Usage Plan 설정**

| 항목 | 설명 |
|------|------|
| 속도 (Rate) | 초당 허용 요청 수 |
| 버스트 (Burst) | 순간적으로 허용하는 최대 요청 수 |
| 할당량 (Quota) | 일/주/월 단위 총 허용 요청 수 |

이 실습에서는 Rate 5, Burst 2로 설정했다. 한도 초과 시 API Gateway가 **429 Too Many Requests**를 반환한다. EC2까지 요청이 도달하지 않는다.

**연결 구조**

```
API Key → Usage Plan → API Stage (dev)
                    ↓
            메서드에 API Key Required 설정
```

Usage Plan 단독으로는 동작하지 않는다. API Key, Stage, 메서드 설정 세 가지가 모두 연결되어야 한다. 설정 변경 후에는 반드시 **재배포**해야 적용된다.

---

#### 검증

```bash
# API Key 없이 → 403
curl -s -o /dev/null -w "%{http_code}" https://1le7zur628.execute-api.ap-southeast-2.amazonaws.com/dev/health

# API Key 있이 → 200
curl -s -H "x-api-key: 발급받은키값" https://1le7zur628.execute-api.ap-southeast-2.amazonaws.com/dev/health
```