# 인증 구조

산돌이의 로그인과 탈퇴가 어떻게 처리되는지 처음 보는 사람에게 설명하는 문서입니다. API와 내부 동작은 각 레포의 문서로 연결합니다. 용어가 낯설면 통합 저장소의 [용어 사전](https://github.com/teamSANDOL/tuk_sandol_team/blob/main/docs/auth/glossary.md)을 함께 봅니다.

## 책임 구분

| 서비스 | 맡는 일 | 맡지 않는 일 |
| --- | --- | --- |
| Keycloak | 계정 저장, 로그인 화면, 토큰 발급, 계정 삭제 | 챗봇 서버에 토큰 전달 |
| auth-relay | 챗봇 로그인 중계, 탈퇴한 사용자의 Apple과 카카오 연동 해제 | 계정 저장, 앱 로그인 |
| sandol_user_service | Keycloak에 넣는 로그인 화면(테마)과 확장(Apple 로그인, 회원 탈퇴) | 서버로 따로 실행되지 않음 |

## 접속 주소

| 호출하는 곳 | Keycloak | auth-relay |
| --- | --- | --- |
| 외부 | `https://auth.handol.app` | `https://<서비스 도메인>/relay` |
| 같은 Docker 네트워크의 다른 서비스 | `http://keycloak:8080/auth` | `http://auth-relay:8000/relay` |

## 토큰 발급자(issuer)

issuer는 토큰을 발급한 곳을 나타내는 주소입니다. 토큰을 검증하는 서비스는 이 값이 맞는지 확인합니다.

- 형식은 `<KC_PUBLIC_URL>/realms/<KC_REALM>`입니다. 두 값은 `.env`에서 정합니다.
- 운영 issuer는 `https://auth.handol.app/realms/Handol`입니다.
- compose와 `.env.example`의 기본값(`https://sandori.kr/auth`, `Sandori`)은 옛 값입니다. 그대로 쓰면 운영과 issuer가 달라집니다.
- 둘 중 하나라도 바꾸면 이미 발급한 토큰의 issuer와 달라져 모든 사용자가 다시 로그인해야 합니다.

## 로그인 흐름

### 앱

앱은 auth-relay를 거치지 않고 Keycloak에서 바로 로그인합니다. Keycloak에 등록된 앱의 client ID는 `handol-app`입니다.

### 챗봇

챗봇에는 로그인 화면이 없어서 auth-relay가 대신 로그인을 진행하고 토큰을 챗봇 서버에 전달합니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant B as 챗봇 서버
    participant R as auth-relay
    participant K as Keycloak
    B->>R: 로그인 링크 요청 (HMAC 서명)
    R-->>B: 로그인 링크
    B-->>U: 로그인 링크 전달
    U->>R: 링크 열기
    R-->>U: Keycloak 로그인 화면으로 이동
    U->>K: 로그인
    K-->>R: 인가 코드 (브라우저 이동)
    R->>K: 인가 코드를 토큰으로 교환
    K-->>R: access token, offline refresh token
    R->>B: 토큰 전달 (HMAC 서명)
    R-->>U: 완료 화면으로 이동
```

- 로그인 링크 요청에는 서명이 필요합니다. 서명이 없거나 틀리면 `401`을 돌려줍니다. compose가 `ISSUE_LINK_AUTH_MODE=enforce`로 고정하므로 끌 수 없습니다. 서명 방법은 [요청 서명 규약](https://github.com/teamSANDOL/sandol-auth-relay#issue_login_link-요청-서명-규약)에 있습니다.
- 로그인 링크의 유효 시간은 기본 10분입니다.
- offline refresh token은 챗봇 서버가 보관하고, access token이 만료되면 Keycloak에 직접 요청해 다시 받습니다.
- 챗봇 서버가 토큰을 받지 못하면 auth-relay는 `502`를 돌려주고 로그인을 끝내지 않습니다.

## 탈퇴 흐름

auth-relay가 탈퇴 정보를 받아야만 계정이 삭제됩니다. Apple과 카카오 연동 해제에 필요한 정보가 계정과 함께 사라지는 것을 막기 위해서입니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant K as Keycloak
    participant R as auth-relay
    participant P as Apple, 카카오
    U->>K: 탈퇴 화면에서 다시 인증하고 탈퇴
    K->>R: 연동 정보를 암호화해 전달
    R->>R: 저장
    R-->>K: 202
    K->>K: 계정 삭제
    K-->>U: 완료 화면
    R->>K: 계정이 삭제되었는지 확인
    R->>P: 토큰 폐기, 연결 해제
```

- auth-relay가 5초 안에 `202`로 응답하지 않으면 Keycloak은 탈퇴를 취소하고 계정을 그대로 둡니다. auth-relay가 꺼져 있으면 아무도 탈퇴할 수 없습니다.
- 연동 해제가 일시적으로 실패하면 매일 01:00(KST)에 다시 시도합니다. 받은 지 7일이 지나도 실패하면 최종 실패로 남깁니다.
- 앱 푸시 기기 등록도 함께 지웁니다. auth-relay에 `HANDOL_BFF_INTERNAL_URL`이 설정되어 있을 때만 동작합니다.
- 탈퇴 화면은 Keycloak 관리자 콘솔에서 켜야 보입니다. [탈퇴 기능 켜기](https://github.com/teamSANDOL/sandol_user_service#keycloak-탈퇴-기능-켜기)를 따릅니다.
- 실패 코드와 재시도 기준은 [탈퇴 후속 처리](https://github.com/teamSANDOL/sandol-auth-relay#탈퇴-후속-처리)에 있습니다.

## Apple이나 카카오에서 연동을 끊은 경우

사용자가 Apple이나 카카오 설정에서 직접 연결을 끊으면 두 회사가 auth-relay에 알려 줍니다.

- 다른 로그인 방법(비밀번호, 패스키, 다른 소셜 계정)이 있으면 해당 연동만 지우고 모든 기기에서 로그아웃합니다.
- 다른 로그인 방법이 없으면 계정을 삭제하고, 위의 탈퇴 흐름으로 이어집니다.
- 다시 가입하거나 다시 연동한 사용자는 건드리지 않습니다. Apple 알림은 늦게 처리되면 계정을 지우지 않고 사람이 확인하도록 남깁니다. 자세한 기준은 [앱 밖 연동 해제 처리](https://github.com/teamSANDOL/sandol-auth-relay#앱-밖-연동-해제-처리)에 있습니다.

## 함께 바꿔야 하는 값

한쪽만 바꾸면 로그인이나 탈퇴가 멈춥니다.

| 바꾸는 것 | 함께 바꿀 곳 | 한쪽만 바꾸면 |
| --- | --- | --- |
| `KC_REALM` | 각 서비스와 통합 저장소 `.env`의 `KC_REALM`, auth-relay `clients.json`의 `realm`과 `issuer` | 토큰 검증 실패 |
| `SANDOL_DELETION_KEY`, `SANDOL_DELETION_KEY_ID` | 이 레포의 `.env`와 `sandol-auth-relay/.env`를 같은 값으로 | 탈퇴가 모두 막힘 |
| 로그인 링크 서명 비밀 | auth-relay `SANDOL_KAKAO_BOT__ISSUE_LINK_SECRET`과 챗봇 `RELAY_ISSUE_LINK_SECRET`을 같은 값으로 | 로그인 링크 발급이 `401` |
| Keycloak 버전 | compose 파일 3개(`docker-compose.yml`, `docker-compose.auth-bak.yml`, `docker-compose.auth-restore.yml`)의 이미지와 버전에 맞는 확장 jar | 확장이 동작하지 않을 수 있음 |
| 확장 jar 파일 이름 | 그 jar를 연결한 compose 파일 | Keycloak이 켜지지 않음 |

`SANDOL_DELETION_KEY`는 되도록 바꾸지 않습니다. 바꾸면 처리가 끝나지 않은 탈퇴 기록을 읽을 수 없습니다.

## 정해지지 않은 것

- 각 서비스가 사용자를 확인하는 기준(`X-User-ID` 헤더 또는 토큰 검증). 통합 저장소의 [인증 문서](https://github.com/teamSANDOL/tuk_sandol_team/tree/main/docs/auth)에서 정하고, 이 문서에는 따로 쓰지 않습니다.
- 연동 해제가 최종 실패했을 때 사용자에게 알리는 방법
- 최종 실패한 탈퇴 기록을 보관하는 기간
