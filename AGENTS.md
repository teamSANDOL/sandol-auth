# 작업 지침

이 레포는 산돌이 인증 서버의 compose 레포이고, 인증 문서의 정본입니다.

## 먼저 읽을 문서

| 작업 | 문서 |
| --- | --- |
| 인증 흐름, 책임 | `docs/auth/flows.md`, `docs/auth/README.md` |
| 배포, 설정 | `docs/operations/deploy.md` |
| 백업, 복원 | `docs/operations/backup.md` |
| auth-relay | `sandol-auth-relay/AGENTS.md` |
| Keycloak 테마와 확장 | `sandol_user_service/AGENTS.md` |

## 규칙

- 기능이나 설정이 바뀌면 같은 변경에서 문서도 고칩니다.
- 각 서비스의 내부 동작은 그 서비스 레포에 쓰고, 여기서는 링크합니다.
- 지금 동작만 씁니다. 정해지지 않은 것은 정해지지 않았다고 씁니다.
- `sandol-auth-relay/`와 `sandol_user_service/`는 서브모듈입니다. 그 안의 변경은 각 레포에서 합니다.
- `docker compose down -v`는 쓰지 않습니다.
- 공개 레포입니다. 서버 주소, 비밀값, 개인 정보를 커밋하지 않습니다.
- 이 파일과 `CLAUDE.md`는 AI가 고치지 않습니다. 바꿀 것이 있으면 사람에게 제안합니다.
