# 처음 온 사람을 위한 안내

이 레포를 처음 보는 사람이 전체를 이해하고 첫 PR을 열 때까지의 순서입니다. 위에서부터 따라 하면 됩니다. Keycloak을 몰라도 괜찮습니다.

## 1. 전체 그림

산돌이 인증은 레포 세 개로 나뉩니다. 고칠 것이 어느 레포에 있는지부터 찾습니다.

| 고치고 싶은 것 | 레포 | 쓰는 언어 |
| --- | --- | --- |
| 로그인·가입 화면, 메일, 회원 탈퇴 확장 | `sandol_user_service` | FTL(화면 템플릿), CSS, JS, Java |
| 챗봇 로그인, 탈퇴 뒤처리, 연동 해제 | `sandol-auth-relay` | Python(FastAPI) |
| 서버를 띄우는 구성, 백업, 인증 전체 문서 | `sandol-auth`(이 레포) | Docker Compose |

`sandol-auth`는 나머지 두 레포를 서브모듈로 담습니다. 서브모듈은 다른 레포의 특정 커밋을 폴더로 연결한 것입니다.

## 2. 읽는 순서

1. [로그인·탈퇴 흐름](auth/flows.md)의 "용어"와 "챗봇 로그인"까지. 나머지는 필요할 때 봅니다.
2. 고칠 레포의 구조 문서: [auth-relay](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/architecture.md) 또는 [sandol_user_service](https://github.com/teamSANDOL/sandol_user_service/blob/main/docs/architecture.md)
3. [작업 규칙](conventions.md)

배포와 백업 문서는 서버를 다룰 때만 읽습니다.

## 3. 내 컴퓨터에서 실행

`git`, [uv](https://docs.astral.sh/uv/)가 필요합니다. 먼저 [README의 실행](../README.md#실행)에 있는 명령으로 레포와 서브모듈을 받습니다.

auth-relay는 Keycloak 없이도 뜨므로 여기서 시작합니다.

```bash
cd sandol-auth-relay
uv sync
uv run pytest -q
```

테스트가 모두 통과하면 준비가 끝난 것입니다. 서버를 띄우는 방법은 [auth-relay의 README](https://github.com/teamSANDOL/sandol-auth-relay#실행)에 있습니다.

화면을 직접 보려면 Keycloak이 필요합니다. 새로 온 사람이 바로 쓸 수 있는 개발용 Keycloak은 아직 없습니다.

## 4. 첫 작업

작은 것 하나를 끝까지 해 봅니다.

- Python: [새 API를 추가하는 예](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/conventions.md#예시-새-api-추가)를 따라 해 보고, 테스트가 통과하면 지웁니다.
- 화면: [문구를 바꾸는 예](https://github.com/teamSANDOL/sandol_user_service/blob/main/docs/conventions.md#예시-화면-문구-바꾸기)를 봅니다.

실제 작업은 [작업 하나의 순서](conventions.md#작업-하나의-순서)대로 PR을 엽니다.

## 5. 막혔을 때

| 상황 | 볼 곳 |
| --- | --- |
| 말의 뜻을 모르겠다 | [용어](auth/flows.md#용어), [Keycloak 용어](https://github.com/teamSANDOL/sandol_user_service/blob/main/docs/architecture.md#keycloak이-하는-일) |
| 서브모듈 폴더가 비어 있다 | [README의 실행](../README.md#실행)에 있는 서브모듈 명령을 다시 실행합니다 |
| `docker compose up`이 실패한다 | [필요한 파일](operations/deploy.md#필요한-파일) |
| 로그인 오류 코드가 나온다 | [로그인 오류 코드](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/api.md#로그인-오류-코드) |
| 문서와 실제가 다르다 | 문서가 틀린 것일 수 있습니다. 팀에 알리고 문서를 고치는 PR을 엽니다 |

물어볼 담당자는 아직 정하지 않았습니다. 정해지면 여기에 적습니다.
