# SSO 전체 구조 다이어그램

이 문서는 아래 3개 저장소를 기준으로 SSO 구조를 한 번에 볼 수 있도록 정리한다.

- `Api-gateway-server`: 외부 진입점, 라우팅, 공통 필터
- `BackEnd`: `auth-service`, 로그인 / OAuth2 / SSO / JWT 발급
- `User-server`: `user-service`, 사용자 / 프로필 / 상태 / 역할 관리

## 1. 전체 아키텍처

```mermaid
flowchart LR
    Client[Web / Mobile Client]
    Gateway[Api-gateway-server]
    Auth[BackEnd<br/>Auth Service]
    User[User-server<br/>User Service]
    Redis[(Redis<br/>refresh token / SSO session)]
    AuthDB[(Auth DB<br/>account / credential / audit)]
    UserDB[(User DB<br/>user / profile / social)]
    OAuth[OAuth2 Provider<br/>Google / Kakao / Naver]

    Client --> Gateway
    Gateway --> Auth
    Gateway --> User

    Auth --> Redis
    Auth --> AuthDB
    Auth --> User
    User --> UserDB
    Auth --> OAuth
```

## 2. 책임 분리

```mermaid
flowchart TB
    subgraph GatewayLayer[Gateway]
        G1[Route by path]
        G2[Forward Authorization header]
        G3[Optional JWT pre-check]
        G4[Common error / logging / rate limit]
    end

    subgraph AuthLayer[BackEnd - Auth Service]
        A1[Login]
        A2[OAuth2 / SSO]
        A3[Access token issuance]
        A4[Refresh token rotation]
        A5[Logout]
        A6[SSO session / ticket]
        A7[Internal auth account API]
    end

    subgraph UserLayer[User-server - User Service]
        U1[User signup]
        U2[Profile management]
        U3[Role / status policy]
        U4[Social account mapping]
        U5[Internal user lookup API]
        U6[JWT validation for protected APIs]
    end
```

## 3. 로그인 흐름

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Api Gateway
    participant A as Auth Service
    participant U as User Service
    participant R as Redis
    participant AD as Auth DB

    C->>G: POST /auth/login
    G->>A: Forward request
    A->>AD: Validate credential
    AD-->>A: Account matched
    A->>U: GET /internal/users/{userId}
    U-->>A: role, status, email
    A->>R: Store refresh token metadata
    A-->>G: access token + refresh token
    G-->>C: Return tokens
```

## 4. 사용자 API 호출 흐름

`User-service`는 게이트웨이를 통과한 요청이라도 토큰을 직접 검증해야 한다.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Api Gateway
    participant U as User Service

    C->>G: GET /users/me + Bearer access token
    G->>G: Optional JWT pre-check
    G->>U: Forward Authorization header
    U->>U: Validate JWT signature, exp, iss, aud
    U->>U: Read sub, role, status claims
    U-->>G: User response
    G-->>C: 200 OK
```

## 5. 회원가입 흐름

외부 회원가입 진입점은 `User-service`로 두고, 인증 계정 생성은 `Auth-service`의 내부 API로 위임한다.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Api Gateway
    participant U as User Service
    participant UD as User DB
    participant A as Auth Service
    participant AD as Auth DB

    C->>G: POST /users/signup
    G->>U: Forward request
    U->>UD: Create user domain data
    UD-->>U: userId created
    U->>A: POST /internal/auth/accounts
    A->>AD: Create auth account
    AD-->>A: account created
    A-->>U: success
    U-->>G: signup success
    G-->>C: 201 Created
```

## 6. 회원가입 실패 보상 흐름

```mermaid
sequenceDiagram
    autonumber
    participant U as User Service
    participant UD as User DB
    participant A as Auth Service
    participant AD as Auth DB

    U->>UD: Create user
    UD-->>U: userId
    U->>A: Create auth account
    A->>AD: Save account
    AD-->>A: failure
    A-->>U: error
    U->>UD: Rollback or mark pending-failed
```

## 7. OAuth2 / SSO 로그인 흐름

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Api Gateway
    participant A as Auth Service
    participant O as OAuth2 Provider
    participant U as User Service
    participant R as Redis

    C->>G: GET /auth/oauth2/authorize/{provider}
    G->>A: Forward request
    A->>R: Create SSO state / session / ticket
    A-->>C: Redirect to provider
    C->>O: Authenticate and consent
    O-->>A: Callback with code
    A->>O: Exchange code for user info
    O-->>A: Provider identity
    A->>U: GET /internal/users/by-social
    alt user exists
        U-->>A: existing userId, role, status
    else new user
        A->>U: POST /internal/users/social
        U-->>A: new userId, role, status
    end
    A->>R: Save refresh token / SSO session
    A-->>G: access token + refresh token
    G-->>C: Final login response
```

## 8. Refresh token 재발급 흐름

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Api Gateway
    participant A as Auth Service
    participant R as Redis
    participant U as User Service

    C->>G: POST /auth/refresh
    G->>A: Forward refresh token
    A->>R: Validate refresh token and rotation state
    R-->>A: valid
    A->>U: GET /internal/users/{userId}
    U-->>A: current role, status
    A->>R: Rotate refresh token
    A-->>G: new access token + new refresh token
    G-->>C: reissued tokens
```

## 9. 로그아웃 / 세션 종료 흐름

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Api Gateway
    participant A as Auth Service
    participant R as Redis

    C->>G: POST /auth/logout
    G->>A: Forward request
    A->>R: Revoke refresh token / session / ticket
    A-->>G: logout success
    G-->>C: 200 OK
```

## 10. 권장 JWT Claim

```mermaid
classDiagram
    class AccessTokenClaims {
        +sub: userId
        +iss: auth-service
        +aud: gateway or service
        +role: USER | ADMIN | SUPER_ADMIN
        +status: ACTIVE | SUSPENDED
        +sid: optional session id
        +exp: expiration
    }
```

## 11. 구현 원칙

- 토큰 발급은 `Auth-service`만 담당한다.
- `Gateway`는 토큰을 발급하지 않는다.
- `User-service`는 게이트웨이 뒤에 있어도 access token을 직접 검증한다.
- 서비스 간 DB 직접 접근은 금지한다.
- `refresh token`과 SSO 세션은 `Redis`로 관리한다.
- 사용자 상태와 역할 정책은 `User-service`가 소유한다.
- 로그인 시 필요한 최소 사용자 정보만 `User-service`에서 조회하거나 캐시로 동기화한다.
