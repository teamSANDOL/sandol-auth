# 작업 지침

산돌이 인증 서버(Keycloak, auth-relay)를 Docker Compose로 묶어 실행하는 레포입니다. 이 파일은 목차입니다. 자세한 내용은 아래 문서에서 읽습니다.

## 작업별로 읽을 문서

| 작업 | 먼저 읽을 문서 |
| --- | --- |
| 로그인, 탈퇴, 토큰 설정 변경 | [docs/auth/README.md](docs/auth/README.md) |
| compose, 환경 변수, 실행, 백업 변경 | [README.md](README.md) |
| auth-relay 코드 | `sandol-auth-relay/README.md` |
| 로그인 화면, Keycloak 확장 | `sandol_user_service/README.md` |
| 서비스끼리 호출할 때의 헤더 규칙 | [통합 저장소 docs/auth](https://github.com/teamSANDOL/tuk_sandol_team/tree/main/docs/auth)의 최신 내용 |

## 지킬 것

- `docker compose down -v`를 실행하지 않습니다. Keycloak 데이터가 지워질 수 있습니다.
- 비밀값, 서버 IP, 테스트 도메인을 커밋하지 않습니다.
- `sandol-auth-relay/`와 `sandol_user_service/`는 서브모듈입니다. 안의 파일은 각 레포에서 고칩니다.
- 설정이나 동작을 바꾸면 같은 PR에서 관련 문서도 고칩니다.
- 같은 내용은 한 문서에만 쓰고, 다른 문서에서는 링크합니다.
- 문서에는 지금 동작하는 내용만 씁니다. 정해지지 않은 것은 추측하지 않고 정해지지 않았다고 씁니다.

compose 파일을 고친 뒤에는 아래 명령으로 문법을 확인합니다. `.env`와 `sandol-auth-relay/.env`가 있어야 합니다.

```bash
docker compose config -q
```

## 이 파일을 고칠 때

AI는 이 파일을 직접 고치지 않고 사람에게 제안합니다. 아래 경우에 제안합니다.

- 위에 적은 문서를 옮기거나 지웠을 때
- 위에 적은 명령이나 규칙이 바뀌었을 때
