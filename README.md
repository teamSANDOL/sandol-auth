# sandol-auth

산돌이 인증 스택(Keycloak, Keycloak DB, auth-relay)을 독립 compose 프로젝트(`name: sandol-auth`)로 운영하는 레포입니다.
루트 레포 [tuk_sandol_team](https://github.com/teamSANDOL/tuk_sandol_team)에서 분리했으며(TASK-185), Keycloak을 별도 서버로 옮길 때 새 서버에서 이 레포만 clone해 띄우는 것이 목적입니다.

## 문서

| 알고 싶은 것 | 문서 |
| --- | --- |
| 로그인과 탈퇴가 처리되는 과정, 서비스별 책임 | [docs/auth/README.md](docs/auth/README.md) |
| auth-relay의 API와 내부 동작 | [sandol-auth-relay](https://github.com/teamSANDOL/sandol-auth-relay#readme) |

## 구성

| 서비스 | 컨테이너 | 설명 |
| --- | --- | --- |
| keycloak-db | `keycloak-db` | Keycloak PostgreSQL (볼륨 `keycloak_db_data`) |
| keycloak | `keycloak` | Keycloak 26.8.1, 테마·Apple IdP jar는 `sandol_user_service` 서브모듈 |
| postgres-exporter-keycloak | `postgres-exporter-keycloak` | Prometheus용 DB exporter |
| auth-relay | `auth-relay` | 챗봇 로그인 중계(`sandol-auth-relay` 서브모듈) |
| db-backup | `sandol-auth-db-backup` | Keycloak 기동 전 `pg_dump` one-shot. 실패하면 keycloak이 뜨지 않음(fail-closed) |
| alloy (profile `standalone`) | `sandol-auth-alloy` | 별도 서버에서만. sandol-auth 로그·cAdvisor 지표를 메인 서버 Loki·Prometheus로 전송(`config/alloy/config.alloy`) |

| 파일 | 용도 |
| --- | --- |
| `docker-compose.yml` | 단독 기동용 기본 구성 |
| `docker-compose.colocated.yml` | 같은 서버에서 루트 프로젝트와 함께 띄울 때만 겹쳐 쓰는 오버라이드(전환 기간) |
| `docker-compose.auth-bak.yml` / `docker-compose.auth-restore.yml` | realm export / import 일회성 작업 |
| `scripts/db-backup.sh` | 백업 스크립트 |
| `scripts/create-pg-exporter-role.sh` | exporter 계정 생성 |
| `docs/migration.md` | 루트에서 이관하는 절차와 롤백 |

## 서브모듈 초기화

```bash
git clone https://github.com/teamSANDOL/sandol-auth && cd sandol-auth
git submodule update --init
cp .env.example .env                       # 값 채우기
cp <기존>/sandol-auth-relay/.env sandol-auth-relay/.env   # auth-relay 설정
```

서브모듈 커밋은 루트 레포의 gitlink와 같은 커밋에 고정되어 있습니다(`sandol_user_service`, `sandol-auth-relay`).
`.gitmodules`가 SSH URL이라 키가 없으면 `git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init`을 씁니다.

## 필요한 파일

- `.env`: `.env.example` 참고. `COMPOSE_PROJECT_NAME`은 넣지 않습니다(`name: sandol-auth`를 덮어씁니다).
- `sandol-auth-relay/.env`: auth-relay 설정(서브모듈 README 참고). `SANDOL_KAKAO_BOT__ISSUE_LINK_SECRET`(= kakao-bot `RELAY_ISSUE_LINK_SECRET`) 필수. `ISSUE_LINK_AUTH_MODE`는 compose가 `enforce`로 덮어씁니다.
- `${SANDOL_DATA_DIR}/auth-relay/clients.json`: auth-relay 클라이언트 목록(읽기 전용 마운트).
- `${SANDOL_DATA_DIR}/auth-relay/deletions`: 회원 탈퇴 기록 저장소(auth-relay 쓰기 마운트, 없으면 생성됨). 이전 시 함께 복사한다.
- `${SANDOL_DATA_DIR}/auth-relay/apple/AuthKey.p8`: Apple 토큰 폐기용 Sign in with Apple 키(root 600). 없어도 기동은 되지만 Apple 토큰 폐기가 재시도 후 실패한다. compose가 `APPLE_PRIVATE_KEY_PATH=/app/secrets/apple/AuthKey.p8`로 고정하므로 relay `.env`에는 적지 않는다.
- 탈퇴 키: `.env`와 `sandol-auth-relay/.env`의 `SANDOL_DELETION_KEY`(같은 값)·`SANDOL_DELETION_KEY_ID=v1`. 이 레포에는 비밀값 생성 스크립트가 없으므로 `openssl rand -base64 32`로 만들거나, 루트 `scripts/generate_secrets.py` 출력에서 `SANDOL_DELETION_KEY`·`SANDOL_DELETION_KEY_ID`를 `sandol-auth` `.env`와 `sandol-auth-relay/.env`에 같은 값으로 넣는다(다른 키는 기존 운영 값을 덮어쓰지 않는다).

## 단독 기동(새 서버)

`.env`에 `COMPOSE_FILE` 줄이 없어야 합니다(`.env.example`의 전환 기간용 줄은 제거).

```bash
docker compose up -d
```

- 볼륨이 없으면 빈 볼륨이 만들어져 **새 Keycloak**으로 뜹니다. 기존 데이터를 옮길 때는 먼저 `docs/migration.md`의 복원 절차(`docker-compose.auth-restore.yml`)를 따릅니다.
- keycloak 8080과 auth-relay 8000을 `${AUTH_BIND_ADDR:-127.0.0.1}`에 publish합니다(기본 루프백이라 외부에서 안 보임, colocated에서도 동일). 관리 포트 9000은 publish하지 않습니다.
- 메인 서버가 닿게 하려면 `AUTH_BIND_ADDR`를 메인 서버와 통신하는 사설 IP로 바꾸고, 방화벽에서 **8080·8000은 메인 서버 IP만 허용**합니다(둘 다 인증 없이 앞단 프록시를 신뢰하는 구성이라 공개 금지).
- `KC_PROXY_TRUSTED_ADDRESSES`(`KEYCLOAK_EDGE_SUBNET` 값)는 Keycloak에 접속하는 메인 서버 gateway의 출발지 주소여야 합니다. 분리 시 `<메인 서버 사설IP>/32`로 설정합니다. 틀리면 X-Forwarded-* 헤더를 신뢰하지 않아 issuer·리다이렉트가 어긋납니다.
- 메인 서버 쪽 설정: gateway `KEYCLOAK_UPSTREAM=<인증 서버 사설IP>:8080`, `AUTH_RELAY_UPSTREAM=<인증 서버 사설IP>:8000`, kakao-bot `AUTH_RELAY_URL=http://<인증 서버 사설IP>:8000/relay` 또는 공개 HTTPS `https://<인증 도메인>/relay`(issue_login_link는 HMAC 요청 서명 필수, compose가 relay에 `ISSUE_LINK_AUTH_MODE=enforce`를 고정; [docs/migration.md](docs/migration.md)).
- 로그·지표 전송: `.env`에 `COMPOSE_PROFILES=standalone`, `LOKI_URL=http://<메인IP>:3100/loki/api/v1/push`, `PROMETHEUS_REMOTE_WRITE_URL=http://<메인IP>:9090/api/v1/write`를 넣고 `docker compose up -d`하면 alloy가 함께 뜹니다(둘 중 하나라도 비면 alloy 기동 실패). 메인 서버에서 Loki 3100·Prometheus 9090을 인증 서버 IP에만 열어야 합니다(루트 compose는 현재 두 포트를 publish하지 않음). 라벨 `collector="sandol-auth"`로 구분됩니다. 같은 서버(colocated)에서는 켜지 않습니다(루트 alloy가 이미 수집해 중복).
- `KC_PUBLIC_URL`(예: `https://sandori.kr/auth`)과 `KC_REALM`(기본 `Sandori`)이 issuer(`<KC_PUBLIC_URL>/realms/<KC_REALM>`)를 정합니다. 바꾸면 기존 토큰의 issuer가 달라집니다. `KC_REALM`은 탈퇴 확장의 `SANDOL_DELETION_REALMS`, relay의 `KC_ADMIN_REALM`, realm 백업에도 쓰입니다.

## 같은 서버에서 루트와 함께 기동(colocated)

루트 프로젝트(`tuk_sandol_team`)가 한 번이라도 떠서 `sandol_network`, `sandol_keycloak_edge` 네트워크와 Keycloak 볼륨이 있어야 합니다.

`.env`에 `COMPOSE_FILE=docker-compose.yml:docker-compose.colocated.yml`을 두면(`.env.example` 기본값) 평범한 `docker compose up -d`도 오버라이드를 적용합니다. 이 값이 없으면 오버라이드가 빠져 keycloak·auth-relay가 루트 네트워크에서 떨어집니다.

```bash
docker compose -f docker-compose.yml -f docker-compose.colocated.yml up -d   # COMPOSE_FILE을 안 쓸 때
```

기동 순서: sandol-auth가 healthy가 된 뒤에 루트를 `up`합니다(meal-service가 기동 시 Keycloak 서비스 계정을 확인하다 실패하면 종료하고, gateway가 meal-service healthy를 기다리기 때문).

- keycloak·auth-relay·exporter가 루트의 `sandol_network`에 붙어 다른 서비스가 `http://keycloak:8080/auth`, `http://auth-relay:8000/relay`로 계속 접근합니다.
- keycloak은 `sandol_keycloak_edge`에 `keycloak-edge` 별칭으로 붙습니다(gateway가 이 이름으로 프록시, `KC_PROXY_TRUSTED_ADDRESSES`는 이 서브넷).
- 네트워크·볼륨 이름은 루트 `COMPOSE_PROJECT_NAME` 접두사가 붙은 실제 이름입니다. `docker network ls`, `docker volume ls`로 확인하고 `.env`의 `SANDOL_NETWORK_NAME`, `KEYCLOAK_DB_VOLUME`, `KEYCLOAK_DATA_VOLUME`을 맞춥니다.
- 오버라이드는 볼륨을 `external: true`로 바꿉니다. 이름이 틀리면 빈 볼륨을 만들지 않고 `external volume ... not found`로 멈춥니다.

## 볼륨 이름 고정 방식

`keycloak_db_data`, `keycloak_data`는 `name: ${KEYCLOAK_DB_VOLUME:-...}`로 이름을 고정해 기존 루트 프로젝트 볼륨(`<루트 프로젝트명>_keycloak_*`)에 그대로 붙습니다.
기본 compose는 non-external이라 빈 서버에서 자동 생성되고, colocated 오버라이드는 external이라 기존 볼륨이 없으면 에러로 멈춥니다(테스트 서버에서 두 동작 모두 확인).

## 백업

`db-backup`은 `up`할 때마다 `${SANDOL_AUTH_BACKUP_DIR:-${SANDOL_DATA_DIR}/backups-auth}/<UTC 타임스탬프>/keycloak.dump`를 만듭니다. 보관 개수는 `BACKUP_KEEP`(기본 10). 수동 실행: `docker compose run --rm db-backup`.
realm 단위 export/import는 `docker-compose.auth-bak.yml`(`name: sandol-auth-backup`), `docker-compose.auth-restore.yml`(`name: sandol-auth-restore`)을 사용합니다.

> **경고**: 두 파일은 운영 Keycloak DB 볼륨을 직접 씁니다. 컨테이너 이름을 운영과 같은 `keycloak-db`·`keycloak`으로 두었으므로 운영 컨테이너가 있으면(멈춘 것도 이름을 차지) 이름 충돌로 실행이 막힙니다(의도된 안전장치). 운영 sandol-auth를 `docker compose down`(`-v` 금지)으로 내린 뒤 실행하세요. 반드시 `-f`로 해당 파일을 지정해 단독으로 실행하고, 끝나면 이 작업을 `down`(`-v` 금지)한 뒤 운영 sandol-auth를 다시 `up`합니다.

export/import 디렉터리는 호스트 `${SANDOL_DATA_DIR}/backups-auth/realm-export`를 컨테이너 `/export`에 bind 마운트합니다(`SANDOL_DATA_DIR` 필수). Keycloak은 uid 1000으로 실행되므로 디렉터리를 먼저 만들고 권한을 줍니다.

```bash
mkdir -p "$SANDOL_DATA_DIR/backups-auth/realm-export" && sudo chown 1000:0 "$SANDOL_DATA_DIR/backups-auth/realm-export"
docker compose -f docker-compose.auth-bak.yml up --abort-on-container-exit --exit-code-from keycloak   # export → 위 디렉터리에 저장
docker compose -f docker-compose.auth-bak.yml down                            # -v 금지
# import: export 파일을 같은 디렉터리에 두고
docker compose -f docker-compose.auth-restore.yml up --abort-on-container-exit --exit-code-from keycloak
docker compose -f docker-compose.auth-restore.yml down
```

`create_host_path: false`라 디렉터리가 없으면 실행이 실패합니다. export 결과에는 사용자 정보가 있으니 보관 권한(600/700)에 주의하세요.

## 주의

- `docker compose down -v`는 Keycloak 데이터를 지울 수 있으므로 쓰지 않습니다.
- healthcheck `start_interval`은 쓰지 않아 Docker 엔진 버전 제약이 없습니다.
- colocated 구성에서는 이 프로젝트의 컨테이너가 루트 `sandol_network`에 붙어 있어, 루트에서 `docker compose down`을 하면 네트워크 삭제(`network sandol_network ... has active endpoints`)에서 실패합니다. 루트를 내려야 하면 순서는 ① 이 레포에서 `docker compose -f docker-compose.yml -f docker-compose.colocated.yml down`(`-v` 금지) → ② 루트 `down` → ③ 이 레포 `up -d`(healthy 대기) → ④ 루트 `up -d`입니다(meal 등은 기동 시 Keycloak을 확인).
- 테스트 도메인, 서버 IP, 비밀값은 커밋하지 않습니다.
