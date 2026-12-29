# 백업과 복원

## 자동 백업

`docker compose up`을 할 때마다 Keycloak이 뜨기 전에 DB를 덤프합니다.

- 위치: `${SANDOL_AUTH_BACKUP_DIR:-${SANDOL_DATA_DIR}/backups-auth}/<UTC 시각>/keycloak.dump`
- 보관: 최근 `BACKUP_KEEP`개(기본 10). 백업 폴더의 다른 하위 폴더도 개수에 들어갑니다.
- 덤프에 실패하면 Keycloak이 뜨지 않습니다.

## 수동 실행

```bash
docker compose run --rm db-backup
```

## 덤프로 되돌리기

> **경고.** 지금 데이터를 지우고 덤프의 내용으로 바꿉니다. 덤프 뒤의 변경은 사라집니다. 덤프 뒤에 탈퇴한 사용자는 다시 생깁니다.

먼저 챗봇 서버 `.env`에 `KC_TOKEN_PURGE_ENABLED=false`를 넣고 `docker compose up -d <서비스>`로 반영합니다. 켜져 있으면 토큰 갱신이 거절되거나 계정이 없을 때 챗봇 서버가 저장된 토큰이나 계정 연결을 지웁니다.

```bash
# 1. 되돌릴 덤프를 백업 폴더 밖에 복사합니다. 새로 백업하면 오래된 폴더가 지워질 수 있습니다
sudo install -m 600 -o "$USER" <백업 폴더>/<UTC 시각>/keycloak.dump ~/restore.dump

# 2. 멈춘 뒤 지금 상태를 백업합니다. keycloak-db는 켜 둡니다
docker compose stop keycloak auth-relay postgres-exporter-keycloak
docker compose run --rm db-backup
```

3. [복원 명령](#복원-명령)을 실행합니다. `exit=0`이 아니면 다시 올리지 말고, 2번에서 만든 백업을 1번 명령으로 `~/restore.dump`에 덮어쓴 뒤 복원 명령을 다시 실행합니다.
4. `docker compose up -d`로 다시 올리고 로그인을 확인합니다. 끝나면 `KC_TOKEN_PURGE_ENABLED`를 `true`로 되돌려 반영하고 `~/restore.dump`를 지웁니다.

### 복원 명령

```bash
docker cp ~/restore.dump keycloak-db:/tmp/restore.dump
docker exec keycloak-db sh -c 'pg_restore -U "$POSTGRES_USER" -d keycloak --clean --if-exists --exit-on-error /tmp/restore.dump; echo exit=$?'
docker exec keycloak-db rm /tmp/restore.dump
```

## 탈퇴 기록

`${SANDOL_DATA_DIR}/auth-relay/deletions/`에는 끝나지 않은 탈퇴 처리가 있습니다. 자동 백업에는 들어가지 않습니다.

- 복사하기 전에 `docker compose stop auth-relay`로 멈춥니다.
- 되돌릴 때는 기존 폴더 위에 덮어쓰지 않습니다. 저장소 파일이 섞입니다. 기존 폴더의 이름을 바꾸고, 복사본을 폴더째 그 자리에 둡니다.
- `SANDOL_DELETION_KEY`가 기록을 만들 때와 다르면 읽지 못합니다.

## realm export / import

> **경고.** 두 작업은 운영 Keycloak DB 볼륨을 직접 씁니다. 그동안 로그인할 수 없습니다. import는 같은 이름의 realm을 파일 내용으로 **덮어씁니다.** 먼저 덤프를 만들어 둡니다.

- 실행 전에 운영 sandol-auth를 `docker compose down`(`-v` 금지)으로 내립니다. 컨테이너 이름이 같아, 운영 컨테이너가 남아 있으면(멈춘 것 포함) 실행이 막힙니다.
- `.env`의 `KEYCLOAK_DB_VOLUME`이 운영 볼륨 이름인지 확인합니다.
- 파일 위치는 `${SANDOL_DATA_DIR}/backups-auth/realm-export`입니다. 먼저 만들고 uid 1000이 읽고 쓸 수 있게 합니다. `mkdir`에는 셸의 `SANDOL_DATA_DIR` 값이 필요합니다.

```bash
sudo mkdir -p "$SANDOL_DATA_DIR/backups-auth/realm-export" && sudo chown 1000:0 "$SANDOL_DATA_DIR/backups-auth/realm-export"

# export
docker compose -f docker-compose.auth-bak.yml up --abort-on-container-exit --exit-code-from keycloak
docker compose -f docker-compose.auth-bak.yml down          # -v 금지

# import (export 파일을 같은 폴더에 둡니다)
docker compose -f docker-compose.auth-restore.yml up --abort-on-container-exit --exit-code-from keycloak
docker compose -f docker-compose.auth-restore.yml down      # -v 금지

# 끝나면 운영 스택을 다시 올립니다
docker compose up -d
```

export 결과에는 사용자 정보가 있습니다. 접근 권한을 제한합니다(600/700).
