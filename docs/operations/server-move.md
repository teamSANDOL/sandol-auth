# 서버 이전과 복귀

Keycloak과 auth-relay를 새 서버로 옮기는 절차입니다. 명령은 `sandol-auth` 폴더에서 실행합니다. `<인증IP>`는 새 인증 서버, `<메인IP>`는 메인 서버의 주소입니다.

## 준비물

- `.env` (`SANDOL_DELETION_KEY`, `SANDOL_DELETION_KEY_ID`, `PG_EXPORTER_PASSWORD` 포함. DB 계정은 기존과 같은 값)
- `sandol-auth-relay/.env` (`SANDOL_DELETION_KEY`가 `.env`와 같아야 합니다. 다르면 옮긴 탈퇴 기록을 읽지 못합니다)
- `${SANDOL_DATA_DIR}/auth-relay/`의 `clients.json`, `apple/AuthKey.p8`(root 600), `deletions/`(빠뜨리면 끝나지 않은 탈퇴 기록이 사라집니다)
- Keycloak DB 덤프(아래 1단계)

키, `.p8`, 덤프는 사설망으로만 보내고, 끝나면 임시 사본을 양쪽에서 지웁니다.

## 값 변경

| 서버 | 파일 | 변수 | 값 |
| --- | --- | --- | --- |
| 인증 | `.env` | `COMPOSE_FILE` | 줄 제거 |
| 인증 | `.env` | `AUTH_BIND_ADDR` | `<인증IP>` |
| 인증 | `.env` | `KEYCLOAK_EDGE_SUBNET` | `<메인IP>/32` (4단계의 출발지 확인 후) |
| 인증 | `.env` | `KC_PUBLIC_URL` | 그대로 (issuer 유지) |
| 인증 | `.env` | `COMPOSE_PROFILES` | `standalone` |
| 인증 | `.env` | `LOKI_URL` | `http://<메인IP>:3100/loki/api/v1/push` |
| 인증 | `.env` | `PROMETHEUS_REMOTE_WRITE_URL` | `http://<메인IP>:9090/api/v1/write` |
| 메인 | 루트 `.env` | `KEYCLOAK_UPSTREAM` | `<인증IP>:8080` |
| 메인 | 루트 `.env` | `AUTH_RELAY_UPSTREAM` | `<인증IP>:8000` |
| 메인 | 루트 `.env` | `KC_INTERNAL_URL` | `http://<인증IP>:8080/auth` |
| 메인 | 챗봇 서버 `.env` | `AUTH_RELAY_URL` | `http://<인증IP>:8000/relay` 또는 `https://<인증 도메인>/relay` |
| 인증 | `sandol-auth-relay/.env` | `HANDOL_BFF_INTERNAL_URL` (handol-bff를 쓸 때) | 메인 서버 게이트웨이의 `/bff` 주소. 앞단 프록시를 거치지 않아야 합니다 |
| 메인 | 루트 `.env` | `BFF_INTERNAL_ALLOWED_IPS` (handol-bff를 쓸 때) | `<인증IP>` |
| 메인 | 루트 compose | loki 3100, prometheus 9090 | `<인증IP>`만 접속하도록 공개 (기본 compose는 열지 않음) |
| 메인 | 루트 `config/monitoring/targets/keycloak.yml` | exporter target | `<인증IP>:9187` |

방화벽에서 8080·8000·9187은 메인 서버만 허용합니다. 9000과 5432는 열지 않습니다. 자세한 절차는 옛 문서의 [서버 분리 설정](https://github.com/teamSANDOL/sandol-auth/blob/d07c1872cb53bce725d55337bdde8cdddb241f46/docs/migration.md#별도-서버로-분리할-때-설정)과 [loki·prometheus 공개](https://github.com/teamSANDOL/sandol-auth/blob/d07c1872cb53bce725d55337bdde8cdddb241f46/docs/migration.md#메인-서버-lokiprometheus-공개-alloy-전송용)를 봅니다.

`.env`를 바꾼 뒤에는 `docker compose up -d <서비스>`로 컨테이너를 다시 만듭니다. `docker compose restart`는 바뀐 값을 읽지 않습니다. 아래에서 "반영합니다"는 이 명령을 뜻합니다.

## 절차

### 1. 기존 서버: 정지 후 덤프

새 서버의 `~/sandol-auth/`에 [레포와 서브모듈](deploy.md#서브모듈-받기)을 먼저 받아 둡니다.

1. 점검 시간을 미리 알립니다.
2. 챗봇 서버 `.env`에 `KC_TOKEN_PURGE_ENABLED=false`를 넣고 반영합니다. 설정이 잘못돼도 저장된 토큰이 지워지지 않게 합니다.
3. 재로그인 없이 토큰이 갱신되는지 확인할 테스트 토큰을 받아 둡니다([갱신 시험 절차](https://github.com/teamSANDOL/sandol-auth/blob/d07c1872cb53bce725d55337bdde8cdddb241f46/docs/migration.md#refresh_token-갱신-확인-전환분리-공통)의 1번).
4. 아래 명령을 실행합니다. 첫 명령의 사용자 수를 적어 둡니다.

```bash
docker exec keycloak-db sh -c 'psql -U "$POSTGRES_USER" -d keycloak -tAc "select count(*) from user_entity"'

# Keycloak을 먼저 정지합니다. keycloak-db는 켜 둡니다
docker compose stop keycloak auth-relay postgres-exporter-keycloak
docker exec keycloak-db sh -c 'pg_dump -U "$POSTGRES_USER" -d keycloak -Fc -f /tmp/move.dump'
docker cp keycloak-db:/tmp/move.dump ~/keycloak-move.dump && docker exec keycloak-db rm /tmp/move.dump
chmod 600 ~/keycloak-move.dump
scp ~/keycloak-move.dump <새 서버>:~/restore.dump
```

auth-relay가 멈춘 상태에서 `deletions/`를 새 서버로 복사합니다.

### 2. 새 서버: 준비와 복원

준비물을 같은 위치에 둡니다. `.env`는 위 표대로 고칩니다. `KEYCLOAK_EDGE_SUBNET`은 아직 기본값으로 둡니다. 이미지는 새 서버에서 준비합니다.

```bash
docker compose pull keycloak-db keycloak postgres-exporter-keycloak
docker compose build auth-relay

docker compose up -d keycloak-db            # healthy가 될 때까지 기다립니다
```

[복원 명령](backup.md#복원-명령)을 실행하고 `exit=0`을 확인합니다. 이어서 다음을 실행합니다.

```bash
docker exec keycloak-db sh -c 'psql -U "$POSTGRES_USER" -d keycloak -tAc "select count(*) from user_entity"'   # 기존 값과 같아야 합니다
bash scripts/create-pg-exporter-role.sh     # exporter 계정은 덤프에 없어 다시 만듭니다
```

사용자 수를 확인한 뒤 다음으로 갑니다. 로그인 세션은 DB에 있어 함께 옮겨집니다. `keycloak_data` 볼륨은 옮기지 않아도 됩니다.

### 3. 새 서버: 전체 기동

```bash
docker compose up -d
```

### 4. 메인 서버 전환

1. 위 표의 메인 서버 값을 바꿉니다.
2. gateway, static-info, meal, 챗봇 서버와, 쓰고 있다면 handol-bff에 반영합니다. loki와 prometheus는 compose에서 포트를 바꿨을 때 함께 반영합니다. `keycloak.yml`만 바꾼 경우에는 prometheus를 다시 띄우지 않아도 됩니다.
3. Keycloak이 보는 게이트웨이의 출발지 주소를 확인합니다. NAT나 터널이 있으면 `<메인IP>`와 다를 수 있습니다([확인 명령](https://github.com/teamSANDOL/sandol-auth/blob/d07c1872cb53bce725d55337bdde8cdddb241f46/docs/migration.md#메인-서버-lokiprometheus-공개-alloy-전송용)의 "출발지 IP 확인").
4. 확인한 주소를 `/32`로 `KEYCLOAK_EDGE_SUBNET`에 넣고 새 서버에서 `docker compose up -d`를 다시 실행합니다.

## 확인

- 새 서버: `docker compose exec auth-relay curl -fsS http://localhost:8000/relay/health`
- 새 서버: `ss -ltn | grep -E ':(8080|8000|9187)\b'`의 주소가 `<인증IP>`
- 메인 서버: `curl -fsS http://<인증IP>:8000/relay/health`
- `<운영 issuer>/.well-known/openid-configuration`이 200이고 `issuer`가 [운영 issuer](../auth/README.md#issuer)와 같음
- 공개 `/relay/health`가 200
- 공개 `/relay/issue_login_link`에 형식이 맞는 본문을 서명 없이 보내면 401(본문이 틀리면 422)
- 챗봇 서버 컨테이너에서 `AUTH_RELAY_URL`의 `/issue_login_link`가 405 또는 422
- Prometheus에서 `up{db="keycloak"}`가 1
- 테스트 토큰이 재로그인 없이 갱신됨(갱신 시험 절차의 2번. 끝나면 3번으로 정리)
- 인증 서버에서 챗봇 서버의 `LOGIN_CALLBACK_URL`에 접속되는지 확인하고, 챗봇 로그인을 한 번 해 봅니다

모두 확인하면 `KC_TOKEN_PURGE_ENABLED`를 `true`로 되돌리고 챗봇 서버에 반영합니다.

## 실패 시 복귀

새 서버가 이미 받은 로그인 등의 변경은 기존 DB에 없습니다. 문제가 있으면 바로 복귀합니다. 아래 번호 순서대로 실행합니다.

1. 새 서버: `docker compose stop auth-relay`
2. 기존 서버의 auth-relay가 멈춰 있는지 확인하고, 기존 서버의 `deletions/`를 다른 이름으로 옮긴 다음, 새 서버의 `deletions/`를 폴더째 그 자리에 복사합니다. 기존 폴더 위에 덮어쓰면 저장소 파일이 섞입니다. 이전 뒤에 받은 탈퇴 기록을 잃지 않기 위해서입니다.
3. 기존 서버: `docker compose up -d`로 다시 올리고 Keycloak이 healthy가 될 때까지 기다립니다.
4. 메인 서버: `KEYCLOAK_UPSTREAM`, `AUTH_RELAY_UPSTREAM`, `KC_INTERNAL_URL`, `AUTH_RELAY_URL`, `BFF_INTERNAL_ALLOWED_IPS`, prometheus target을 원래 값으로 되돌립니다. `keycloak.yml`은 `git checkout -- config/monitoring/targets/keycloak.yml`로 되돌립니다. 백업 파일을 `cp`로 되돌렸다면 권한이 644인지 확인합니다. loki 3100과 prometheus 9090을 열었던 compose 설정과 방화벽 규칙도 되돌려 포트를 닫습니다.
5. 메인 서버: 위 "4. 메인 서버 전환"에서 반영한 서비스에 다시 반영합니다.
6. 확인 후 `KC_TOKEN_PURGE_ENABLED`를 `true`로 되돌리고 챗봇 서버에 반영합니다.
7. 새 서버: `docker compose down` (`-v` 금지)
