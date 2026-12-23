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

덤프를 되돌리는 명령은 [server-move.md](server-move.md)의 복원 단계(`pg_restore`)를 봅니다. 운영 중인 서버에서는 먼저 `docker compose stop keycloak auth-relay postgres-exporter-keycloak`으로 멈추고, `keycloak-db`는 켜 둡니다. 복원하면 덤프 뒤의 변경은 사라집니다.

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

# 끝나면 운영 스택을 다시 올립니다 (같은 서버 배치이고 COMPOSE_FILE이 없으면 -f 두 개를 지정)
docker compose up -d
```

export 결과에는 사용자 정보가 있습니다. 접근 권한을 제한합니다(600/700).
