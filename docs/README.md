# 문서 목록

## 이 레포의 문서

| 문서 | 내용 |
| --- | --- |
| [onboarding.md](onboarding.md) | **처음 온 사람이 볼 문서.** 전체 그림, 읽는 순서, 실행, 첫 작업 |
| [conventions.md](conventions.md) | 브랜치, 커밋, PR, 서브모듈 갱신, 문서 쓰기 (예시안) |
| [auth/README.md](auth/README.md) | 책임 구분, 접속 경로, issuer, 로그인 뒤 사용자 확인, 인증 변경 절차 |
| [auth/flows.md](auth/flows.md) | 꼭 지킬 규칙, 로그인, 탈퇴, 연동 해제 흐름 |
| [operations/deploy.md](operations/deploy.md) | 구성, 배치, 공개 주소가 닿는 길, 설정, 기동 |
| [operations/backup.md](operations/backup.md) | 백업, 복원, 탈퇴 기록, realm export/import |

## 하위 서비스 (서브모듈)

| 서비스 | 하는 일 | 문서 |
| --- | --- | --- |
| sandol-auth-relay | 챗봇 로그인 중계, 탈퇴·연동 해제 처리 | [연동 계약](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/api.md), [내부 동작](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/architecture.md), [설정과 운영 확인](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/operations.md), [API 명세](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/openapi.json) |
| sandol_user_service | Keycloak 테마, Keycloak 확장(Apple 로그인, 회원 탈퇴) | [Keycloak과 레포 구조](https://github.com/teamSANDOL/sandol_user_service/blob/main/docs/architecture.md), [로그인 테마](https://github.com/teamSANDOL/sandol_user_service/blob/main/docs/keycloak-login-themes.md), [회원 탈퇴 확장](https://github.com/teamSANDOL/sandol_user_service/blob/main/docs/account-deletion.md) |
