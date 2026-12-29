# 로그인·탈퇴 흐름

## 꼭 지킬 규칙

여러 서비스에 걸친 규칙입니다. auth-relay에서는 AI 세션이 시작될 때 이 절만 불러옵니다. 제목을 바꾸지 말고 짧게 유지합니다.

- 게이트웨이는 토큰을 검증하지 않습니다. 사용자와 권한은 요청을 받은 서비스가 확인합니다. 모든 서비스가 따를 확인 방식은 [정해지지 않았으므로](https://github.com/teamSANDOL/sandol-auth/blob/main/docs/auth/README.md#정해지지-않음), 새로 만들 때는 고른 방식을 사람에게 알립니다.
- 토큰의 issuer는 항상 [공개 주소](https://github.com/teamSANDOL/sandol-auth/blob/main/docs/auth/README.md#issuer)입니다. 내부 주소로 Keycloak을 불러도 바뀌지 않으므로, 내부 주소로 만든 값과 비교하지 않습니다.
- 서비스끼리 주고받는 요청의 형식, 서명, 비밀을 바꾸면 양쪽을 함께 바꿉니다.
- 이 문서의 흐름이나 규칙이 바뀌는 변경은 [인증 변경 절차](https://github.com/teamSANDOL/sandol-auth/blob/main/docs/auth/README.md#인증-변경-절차)를 따릅니다.

## 용어

| 용어 | 뜻 |
| --- | --- |
| Keycloak | 계정과 비밀번호를 관리하고 토큰을 발급하는 인증 서버 |
| auth-relay | 챗봇 로그인을 중계하고 탈퇴·연동 해제를 처리하는 서버 |
| 챗봇 서버 | 카카오 챗봇 요청을 받는 서버 |
| client | Keycloak에 등록한 앱. 챗봇과 모바일 앱은 서로 다른 client를 씁니다 |
| 토큰 | 로그인했음을 증명하는 값. 만료되면 refresh token으로 새로 받습니다 |
| code | 로그인 직후 받는 일회용 값. 토큰으로 바꿔야 쓸 수 있습니다 |
| PKCE | code를 가로채도 토큰으로 바꾸지 못하게 하는 확인 절차 |
| 연동 | Keycloak 계정에 카카오·Apple 계정을 연결한 상태 |

## 챗봇 로그인 (auth-relay 경유)

**시작 조건.** 로그인하지 않은 사용자가 챗봇에서 로그인을 요청합니다. 이미 로그인되어 있으면 챗봇 서버가 링크를 만들지 않습니다.

**처리.**

```mermaid
sequenceDiagram
    actor U as 사용자
    participant B as 챗봇 서버
    participant R as auth-relay
    participant K as Keycloak
    U->>B: 로그인 요청
    B->>R: 로그인 링크 발급 요청 (서명 포함)
    R-->>B: 로그인 링크
    B-->>U: 로그인 버튼
    U->>R: 링크 열기
    R-->>U: Keycloak 로그인 화면으로 이동
    U->>K: 로그인
    K-->>U: auth-relay로 돌려보냄 (code)
    U->>R: code 전달
    R->>K: code를 토큰으로 교환 (PKCE)
    K-->>R: 토큰
    R->>B: 로그인 결과와 토큰 전달 (서명 포함)
    B->>B: 검증 후 챗봇 사용자와 계정 연결
    B-->>R: 성공
    R-->>U: 로그인 완료 화면
```

서명은 보낸 쪽이 약속된 서버인지 확인하는 값입니다.

**결과.** 챗봇 서버가 챗봇 사용자와 Keycloak 계정을 연결하고 토큰을 저장합니다. auth-relay는 토큰을 저장하지 않습니다. 사용자는 로그인 완료 화면으로 이동합니다. 링크를 만들 때 허용된 경로를 지정하면 그 경로로 이동합니다.

**중요한 예외.**

- 링크는 발급 후 기본 10분 동안만 쓸 수 있습니다.
- 서명이 없거나 틀린 발급 요청은 거절합니다.
- 로그인 화면에서 돌아온 주소는 한 번만 쓸 수 있습니다. 다시 열면 실패합니다.
- 토큰 교환이나 챗봇 서버 전달이 실패하면 로그인은 완료되지 않습니다.

요청 형식, 서명, 오류 응답은 [연동 계약](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/api.md)에 있습니다.

## 앱 로그인 (Keycloak과 직접)

**시작 조건.** 사용자가 앱에서 로그인을 시작합니다. 앱의 client는 `handol-app`입니다.

**처리.** 앱은 auth-relay를 거치지 않고 Keycloak에 로그인을 요청합니다(PKCE 포함). 로그인 화면은 `handol-app` 테마입니다. Apple 로그인은 앱이 Apple에서 받은 identity token(Apple이 사용자를 확인해 주는 토큰)을 Keycloak 토큰으로 바꾸는 방식(토큰 교환)을 지원합니다.

**결과.** 앱이 Keycloak의 토큰을 받습니다.

**중요한 예외.** 토큰 교환으로 처음 가입하면 Keycloak의 가입 확인 화면이 나오지 않습니다.

`handol-app` client 설정은 Keycloak DB에 있습니다. 앱의 토큰 저장과 갱신 방식은 이 레포에서 정하지 않습니다.

## 로그인 뒤 서비스 호출

**시작 조건.** 앱이나 챗봇 서버가 로그인한 사용자를 대신해 서비스 API를 부릅니다.

**처리.**

| 부르는 쪽 | 경로 | 사용자를 알리는 헤더 |
| --- | --- | --- |
| 앱 | 게이트웨이를 거쳐 공지·학식·static-info(정적 정보)와 handol-bff(앱 전용 서버)로 | 로그인했으면 `Authorization: Bearer <access token>`. 일부 공개 조회에는 붙이지 않음 |
| 챗봇 서버 | 게이트웨이를 거치지 않고 Docker 네트워크에서 서비스로 바로 | `Authorization: Bearer <access token>`과 `X-User-ID: <Keycloak 사용자 ID>` |

사용자는 요청을 받은 서비스가 [확인합니다](#꼭-지킬-규칙). 방식은 서비스마다 다릅니다. 해당 레포([static-info](https://github.com/teamSANDOL/sandol-static-info-service#주요-api), [meal](https://github.com/teamSANDOL/sandol_meal_service), [챗봇 서버](https://github.com/teamSANDOL/sandol_kakao_bot_service))를 봅니다.

**토큰이 만료되면.** 챗봇 서버는 access token이 곧 만료되면 Keycloak에서 직접 갱신하고, 새 토큰으로 바꿔 저장합니다. refresh token도 쓸 수 없으면 사용자에게 다시 로그인하라고 안내합니다. auth-relay는 갱신에 관여하지 않습니다.

## 회원 탈퇴

> **auth-relay가 멈추면 탈퇴가 막힙니다.** Keycloak은 auth-relay가 접수했다는 응답(202)을 받아야 사용자를 삭제합니다.

**시작 조건.** `KC_REALM` realm의 사용자를 삭제할 때입니다. 사용자가 Keycloak 탈퇴 화면을 쓰는 경우와 관리자가 관리 API로 삭제하는 경우 모두 해당합니다. 탈퇴 화면은 realm에서 Delete Account를 켜고, 기본 역할에 `account` client의 `delete-account`를 넣어야 쓸 수 있습니다([켜는 방법](https://github.com/teamSANDOL/sandol_user_service/blob/main/docs/account-deletion.md#keycloak-탈퇴-기능-켜기)).

**처리.**

```mermaid
sequenceDiagram
    actor U as 사용자
    participant K as Keycloak
    participant R as auth-relay
    participant E as 앱 서버·Apple·카카오
    U->>K: 탈퇴 (다시 로그인해 확인)
    K->>R: 암호화한 연동 정보 전달
    alt 202 응답
        R-->>K: 접수
        K->>K: 사용자 삭제
        R->>K: 실제로 삭제됐는지 확인
        R->>E: 푸시 기기 삭제(설정했을 때), Apple 토큰 폐기, 카카오 연결 해제
    else 202가 아니거나 응답 없음
        K->>K: 삭제 취소
    end
```

**결과.** 계정이 삭제되고, 외부 서비스 정리는 auth-relay가 뒤에서 처리합니다. 푸시 기기는 auth-relay에 `HANDOL_BFF_INTERNAL_URL`을 설정했을 때만 지웁니다. 실패하면 일정 기간 다시 시도합니다.

**중요한 예외.**

- auth-relay가 꺼져 있거나, 기본 5초 안에 답하지 않거나, 두 쪽의 암호화 키(`SANDOL_DELETION_KEY`)가 다르면 계정은 그대로 남습니다.
- 관리 API로 삭제하다 막히면 503 `account_deletion_unavailable`을 받습니다. 탈퇴 화면에서는 이 응답이 앱에 전달되지 않습니다.
- 탈퇴에 성공해도 앱으로 자동으로 돌아가지 않습니다. 앱은 토큰 갱신을 시도해 계정이 남아 있는지 확인해야 합니다.
- 외부 서비스 정리의 최종 실패는 기록으로 남습니다. 알림 방식과 보존 기한은 정해지지 않았습니다.

## 카카오·Apple 쪽에서 연동을 끊은 경우

**시작 조건.** 카카오나 Apple이 auth-relay의 웹훅(외부 서비스가 알려 주는 요청)으로 알립니다. 카카오 연결 해제, 카카오 계정 상태 변경, Apple 서버 알림이 있습니다.

**처리.** auth-relay가 알림을 확인한 뒤 Keycloak 관리 API로 반영합니다.

**결과.**

- 다른 로그인 수단이 있으면 로그인 세션을 끊고 해당 연동만 지웁니다.
- 다른 로그인 수단이 없으면 사용자를 삭제합니다. 이 삭제도 위의 회원 탈퇴 절차를 거칩니다.

**중요한 예외.**

- 그 사이 다시 가입하거나 연동한 계정은 연동 해제나 삭제를 하지 않습니다.
- 일부 경우는 자동으로 삭제하지 않고 사람이 확인해야 합니다.
- Apple의 이메일 전달 끔·켬은 계정 속성만 바꿉니다.

판정 기준과 재시도는 [auth-relay 내부 동작](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/architecture.md), 웹훅 설정은 [설정과 운영 확인](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/operations.md)에 있습니다.
