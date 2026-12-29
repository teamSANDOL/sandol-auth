# 인증 개요

인증 흐름은 [flows.md](flows.md)에 있습니다. 이 문서는 누가 무엇을 맡는지와 어디로 접속하는지를 정리합니다. 각 서비스의 내부 동작은 해당 레포의 문서가 설명합니다.

## 책임

| 대상 | 맡는 것 | 맡지 않는 것 | 담당자 |
| --- | --- | --- | --- |
| sandol-auth (이 레포) | 인증 서버의 배치, 기동, 백업 | 각 서비스의 내부 동작 | 미정 |
| Keycloak | 계정, 로그인 화면, 토큰 발급, 외부 계정(카카오·Apple) 연결 | 챗봇 사용자와 계정의 연결 정보 저장 | 미정 |
| auth-relay | 챗봇 로그인 중계, 탈퇴 뒤처리, 앱 밖 연동 해제 처리 | 계정 저장, 앱 로그인 | 미정 |
| sandol_user_service | Keycloak 테마와 확장(Apple 로그인, 회원 탈퇴) | Keycloak 기동과 운영 | 미정 |
| 게이트웨이 | 공개 경로를 Keycloak과 auth-relay로 전달 | 토큰 검증 | 미정 |
| 각 서비스 | 자기 API의 사용자 확인과 권한 판단 | 계정과 비밀번호 관리 | 미정 |

realm(사용자와 설정을 묶는 Keycloak의 단위), client(Keycloak에 등록한 앱), 외부 계정 제공자 설정의 실제 적용값은 Keycloak DB에 있습니다.

## 접속 경로

### 공개 경로 (게이트웨이)

| 경로 | 가는 곳 | 용도 |
| --- | --- | --- |
| `/auth/` | Keycloak | 로그인 화면, 토큰, 관리 |
| `/relay/login/…`, `/relay/oidc/callback` | auth-relay | 챗봇 로그인 |
| `/relay/issue_login_link` | auth-relay | 로그인 링크 발급 (서명 필수) |
| `/relay/webhooks/…` | auth-relay | 카카오·Apple이 보내는 알림 |
| `/relay/health` | auth-relay | 상태 확인 |
| `/login-complete/` | 게이트웨이 정적 화면 | 챗봇 로그인 완료 |

운영의 공개 인증 주소는 `https://auth.handol.app/`입니다. `/auth` 없이 씁니다(예: `https://auth.handol.app/realms/Handol`). NPM이 앞에 `/auth/`를 붙여 게이트웨이로 보내므로 위 표의 `/auth/` 경로를 거칩니다. [닿는 길](../operations/deploy.md#authhandolapp이-keycloak에-닿는-길)

### 내부 경로

| 주소 | 용도 |
| --- | --- |
| `http://keycloak:8080/auth` | 같은 Docker 네트워크에서 Keycloak 호출 |
| `http://auth-relay:8000/relay` | 같은 Docker 네트워크에서 auth-relay 호출 |
| `/relay/internal/account-deletions` | Keycloak이 auth-relay에 탈퇴를 전달하는 전용 경로. 공개 경로로 부르면 거절합니다 |
| `postgres-exporter-keycloak:9187` | Prometheus 수집 |

별도 서버에서는 서비스 이름 대신 인증 서버의 주소를 씁니다. 포트를 여는 범위는 [deploy.md](../operations/deploy.md)에 있습니다.

## issuer

issuer는 토큰을 발급한 곳을 나타내는 주소입니다. `<KC_PUBLIC_URL>/realms/<KC_REALM>`이며, 요청이 어느 경로로 들어와도 바뀌지 않습니다. 설정값을 바꾸면 기존 토큰의 issuer와 달라져 다시 로그인해야 합니다.

운영 issuer는 `https://auth.handol.app/realms/Handol`입니다.

> **주의.** compose와 `.env.example`의 기본값(`https://sandori.kr/auth`, `Sandori`)은 옛 값입니다. 운영에서는 `.env`에 `KC_PUBLIC_URL=https://auth.handol.app`과 `KC_REALM=Handol`을 반드시 설정합니다.

## API 명세

auth-relay API 명세의 원본은 auth-relay의 [OpenAPI](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/openapi.json)입니다. 게이트웨이는 외부에서 오는 명세·문서 요청을 열어 주지 않습니다. 호출 방법은 [연동 계약](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/api.md)을 봅니다.

## 로그인 뒤 사용자 확인

### 지금

[로그인 뒤 서비스 호출](flows.md#로그인-뒤-서비스-호출)에 있습니다.

### 정해지지 않음

- 통일 방식(`X-User-ID` 헤더, Keycloak이 공개하는 검증용 키인 JWKS를 이용한 서비스별 토큰 검증, 게이트웨이 검증)은 팀이 정하지 않았습니다.
- 이 레포는 그 방식을 정하지 않습니다.

## 인증 변경 절차

여러 서비스에 걸친 [흐름](flows.md)이 바뀔 때 씁니다. 한 서비스 안에서만 바뀌면 그 레포에서만 고칩니다.

1. 이 레포에서 시작합니다. `git submodule update --init`으로 auth-relay와 sandol_user_service를 함께 받아 봅니다. 서브모듈의 변경은 그 폴더에서 새 브랜치를 만들어 그 레포에 PR을 엽니다.
2. 서비스 레포에서 일하다 이 문서도 고쳐야 하면, 이 레포를 서비스 폴더 **밖**의 새 폴더에 받아 문서 PR을 따로 엽니다.
3. 두 PR의 본문에 서로의 링크와 병합 순서를 적습니다.
4. 권한이 없어 PR을 열 수 없으면, 고칠 파일과 문장을 서비스 PR 본문에 적고 사람에게 알립니다.

병합 순서: 이 문서는 지금 동작만 설명하므로 동작을 먼저 바꿉니다.

1. 서비스 PR. 서비스끼리 주고받는 형식이 바뀌면 받는 쪽을 먼저 병합하고, 옮기는 동안 옛 형식도 받습니다.
2. 이 레포의 PR. 그때까지 초안으로 둡니다. 서비스 PR이 병합되면 서브모듈을 그 `main` 커밋으로 갱신하고 문서와 함께 병합합니다.

동작이 바뀌지 않는 문서 수정은 이 레포의 PR만으로 됩니다.
