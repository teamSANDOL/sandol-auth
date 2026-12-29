# 작업 규칙 (예시안)

인증 레포 세 개에서 브랜치를 만들고 PR을 병합하기까지의 규칙입니다. **팀이 정한 규칙이 아니라 예시안입니다.** 항목마다 지금 상태를 표시했습니다.

- **[지금]** 최근 커밋과 PR에서 이미 하고 있는 방식
- **[제안]** 아직 정하지 않아 예시로 적은 것

코드 규칙은 레포마다 다르므로 각 레포에 있습니다: [auth-relay](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/conventions.md), [sandol_user_service](https://github.com/teamSANDOL/sandol_user_service/blob/main/docs/conventions.md).

## 작업 하나의 순서

1. 유달리에서 태스크 번호를 확인합니다. (예: `TASK-37`)
2. 고칠 레포의 최신 `main`에서 브랜치를 만듭니다.
3. 코드, 테스트, 문서를 함께 고칩니다.
4. 커밋하고 PR을 엽니다.
5. 리뷰를 받고 병합합니다.
6. 하위 레포를 고쳤다면 [서브모듈을 갱신](#하위-레포의-변경-반영-지금)합니다. **이것을 빼면 서버에 반영되지 않습니다.**

여러 서비스가 함께 바뀌면 [인증 변경 절차](auth/README.md#인증-변경-절차)를 따릅니다.

## 브랜치 [지금]

`<종류>/<짧은 영어 설명>(TASK-번호)`로 짓습니다. 괄호가 있으므로 명령에서는 따옴표로 감쌉니다.

```bash
git switch main && git pull
git switch -c "fix/verify-email-continue(TASK-37)"
```

## 커밋 [지금]

`<종류>: <무엇을 어떻게 했는지> (TASK-번호)`로 씁니다.

| 종류 | 쓰는 때 |
| --- | --- |
| `feat` | 기능 추가 |
| `fix` | 잘못된 동작 수정 |
| `refactor` | 동작은 그대로 두고 코드 정리 |
| `docs` | 문서만 수정 |
| `chore` | 설정, 의존성, 서브모듈 갱신 |

| | 예 |
| --- | --- |
| 좋음 | `fix: healthcheck start_interval 제거로 Docker 25 미만 호환 (TASK-195)` |
| 나쁨 | `fix: 버그 수정` (무엇이 바뀌었는지 알 수 없음) |

## PR

- **[지금]** 제목은 커밋과 같은 형식으로 씁니다.
- **[제안]** PR 하나에는 목적 하나만 담습니다.
- **[제안]** 작성자가 아닌 한 명이 확인한 뒤 병합합니다.
- **[제안]** 확인하지 못한 것은 숨기지 않고 본문에 적습니다.

본문 예시입니다.

```markdown
## 요약
이메일 인증 화면에서 메일을 다시 보내지 않고 인증 여부를 확인합니다.

- 지금까지는 "계속"을 누를 때마다 메일이 다시 갔습니다.

## 배포
테마만 바뀝니다. 서브모듈을 갱신한 뒤 캐시를 지우고 Keycloak을 재시작합니다.

## 확인
- 했음: 인증 전과 후에 버튼을 눌러 화면 확인
- 못 함: 실제 메일 발송

TASK-37
```

리뷰할 때 볼 것입니다. **[제안]**

- 요약에 적힌 대로 동작하나요?
- 실패하는 경우도 처리하고 테스트했나요?
- 비밀값, 서버 주소, 개인 정보가 들어 있지 않나요?
- 바뀐 동작이 문서에도 반영됐나요?

## 하위 레포의 변경 반영 [지금]

하위 레포의 PR이 병합돼도 `sandol-auth`는 예전 커밋을 가리킵니다. `sandol-auth`에서 PR을 하나 더 엽니다. 다음은 auth-relay의 예입니다.

```bash
git switch main && git pull
git switch -c "chore/relay-bump(TASK-23)"
git -C sandol-auth-relay fetch origin
git -C sandol-auth-relay checkout origin/main
git add sandol-auth-relay
git commit -m "chore(submodule): auth-relay BFF 탈퇴 기기 삭제 반영 (TASK-23)"
```

PR 본문에는 병합된 하위 레포 PR의 링크를 적습니다. 서버 반영은 [배포 문서](operations/deploy.md)를 봅니다.

## 문서 쓰기 [제안]

- 처음 보는 사람이 읽는다고 생각하고 씁니다. 줄임말과 전문 용어는 처음 나올 때 풀어 씁니다.
- 지금 동작만 씁니다. 바뀐 이력은 커밋과 PR에 남깁니다.
- 같은 내용을 두 곳에 쓰지 않습니다. 책임 있는 레포에 쓰고 나머지는 링크합니다.
- 정해지지 않은 것은 정해지지 않았다고 씁니다.

| | 예 |
| --- | --- |
| 좋음 | `.env`를 바꾸면 `docker compose up -d <서비스>`로 다시 만듭니다. `restart`는 새 값을 읽지 않습니다. |
| 나쁨 | 환경 변수 변경 시 적절히 재기동한다. (무엇을 해야 하는지 알 수 없음) |

흐름을 설명할 때는 **시작 조건, 처리, 결과, 중요한 예외** 순서로 씁니다. 실제 예는 [챗봇 로그인](auth/flows.md#챗봇-로그인-auth-relay-경유)입니다.

서비스 레포에 두는 문서의 예입니다. 필요한 것만 만듭니다.

| 파일 | 답하는 질문 |
| --- | --- |
| `README.md` | 무엇을 하는 레포이고 어떻게 실행하나 |
| `docs/architecture.md` | 폴더와 처리 흐름은 어떻게 되어 있나 |
| `docs/conventions.md` | 새 코드를 어디에, 어떻게 쓰나 |
| `docs/api.md` | 다른 서비스가 어떻게 부르나 |
| `docs/operations.md` | 무엇을 설정하고 어떻게 확인하나 |
