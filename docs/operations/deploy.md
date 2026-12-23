# 구성과 기동

## 컨테이너

| 컨테이너 | 하는 일 |
| --- | --- |
| `keycloak-db` | Keycloak의 PostgreSQL |
| `sandol-auth-db-backup` | Keycloak이 뜨기 전에 DB를 한 번 덤프하고 끝납니다 |
| `keycloak` | Keycloak 26.8.1 |
| `auth-relay` | 챗봇 로그인 중계 |
| `postgres-exporter-keycloak` | Prometheus용 DB 지표 |
| `sandol-auth-alloy` | 별도 서버에서만 켭니다. 로그와 컨테이너 지표를 메인 서버로 보냅니다 |

기동 순서는 다음과 같습니다.

1. `keycloak-db`가 healthy가 됩니다.
2. DB 백업이 성공합니다. 실패하면 Keycloak은 뜨지 않습니다.
3. `keycloak`이 healthy가 됩니다. 1~2분 걸릴 수 있습니다.
4. `auth-relay`가 뜹니다.

8080, 8000, 9187 포트는 `AUTH_BIND_ADDR`(기본 루프백)에만 엽니다. Keycloak 관리 포트 9000과 DB 포트는 열지 않습니다.

## 두 가지 배치

| 항목 | 별도 서버 (기본 compose만) | 같은 서버 (colocated 파일 추가) |
| --- | --- | --- |
| 다른 서비스와의 연결 | 메인 서버에서 인증 서버의 포트로 접속 | 루트 프로젝트의 Docker 네트워크를 함께 사용 |
| Keycloak 볼륨 | 없으면 새로 만듭니다(빈 Keycloak) | 기존 볼륨이 없으면 오류로 멈춥니다 |
| `AUTH_BIND_ADDR` | 메인 서버가 닿는 주소 | 기본값(루프백) |
| alloy | 켭니다 | 켜지 않습니다(루트가 이미 수집) |

```mermaid
flowchart LR
    U[사용자] --> GW[게이트웨이]
    BOT[챗봇 서버] --> RL
    subgraph AUTH[sandol-auth]
        KC[keycloak]
        RL[auth-relay]
        DB[(keycloak-db)]
    end
    GW -->|/auth/| KC
    GW -->|/relay/| RL
    RL --> KC
    KC -->|탈퇴 전달| RL
    KC --> DB
```

별도 서버에서 챗봇 서버는 인증 서버의 주소나 공개 HTTPS 경로로 접속합니다.

## 서브모듈 받기

```bash
git clone https://github.com/teamSANDOL/sandol-auth && cd sandol-auth
git submodule update --init
cp .env.example .env    # 값 채우기
```

`.gitmodules`는 SSH 주소입니다. SSH 키가 없으면 다음 명령을 씁니다.

```bash
git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init
```

## 필요한 파일

`.env`의 값은 `.env.example`의 설명을 봅니다. 그 밖에 다음이 필요합니다.

| 파일 | 내용 |
| --- | --- |
| `sandol-auth-relay/.env` | auth-relay 설정([설정 문서](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/operations.md)). `SANDOL_DELETION_KEY`·`SANDOL_DELETION_KEY_ID`는 `.env`와 같은 값, `SANDOL_KAKAO_BOT__ISSUE_LINK_SECRET`은 챗봇 서버의 `RELAY_ISSUE_LINK_SECRET`과 같은 값 |
| `${SANDOL_DATA_DIR}/auth-relay/clients.json` | auth-relay client 목록. 기동 전에 파일로 있어야 합니다 |
| `${SANDOL_DATA_DIR}/auth-relay/deletions/` | 탈퇴 기록. 지우거나 빠뜨리면 끝나지 않은 탈퇴 처리가 사라집니다 |
| `${SANDOL_DATA_DIR}/auth-relay/apple/AuthKey.p8` | Apple 토큰 폐기용 키(root 600). 없어도 기동하지만 Apple 토큰 폐기가 실패합니다 |

`ISSUE_LINK_AUTH_MODE`, `APPLE_PRIVATE_KEY_PATH`, `KC_ADMIN_URL`, `KC_ADMIN_REALM`, `DELETION_STORE_DIR`는 compose가 정하므로 relay `.env`에 적지 않아도 됩니다.

## 별도 서버에서 단독 기동

`.env`를 고칩니다.

- `COMPOSE_FILE` 줄을 지웁니다.
- `AUTH_BIND_ADDR`에 메인 서버가 접속할 이 서버의 주소를 넣습니다.
- `KEYCLOAK_EDGE_SUBNET`에 게이트웨이의 출발지 주소를 넣습니다.
- 로그와 지표를 메인 서버로 보내려면 `COMPOSE_PROFILES=standalone`, `LOKI_URL`, `PROMETHEUS_REMOTE_WRITE_URL`을 넣습니다.

```bash
docker compose up -d
bash scripts/create-pg-exporter-role.sh   # 새 DB라면 한 번. DB 지표용 계정을 만듭니다
```

- 볼륨이 없으면 **새 Keycloak**이 만들어집니다. 기존 데이터를 옮길 때는 먼저 [server-move.md](server-move.md)를 따릅니다.
- 8080·8000·9187 포트는 메인 서버에서만 접속할 수 있게 방화벽을 설정합니다. 공개하면 안 됩니다.

## 같은 서버에서 기동

루트 프로젝트(`tuk_sandol_team`)가 만든 네트워크와 Keycloak 볼륨이 있어야 합니다. 실제 이름은 `docker network ls`, `docker volume ls`로 확인해 `.env`에 맞춥니다.

1. 이 레포를 먼저 올립니다. `.env`에 `COMPOSE_FILE` 줄이 있으면 `docker compose up -d`로 충분합니다. 없으면 다음 명령을 씁니다.
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.colocated.yml up -d
   ```
2. Keycloak이 healthy가 된 뒤 루트 프로젝트를 올립니다.

## 루트를 내려야 할 때

이 레포의 컨테이너가 루트 네트워크에 붙어 있어, 루트만 먼저 내리면 네트워크 삭제에서 실패합니다. 다음 순서를 지킵니다.

1. 이 레포: `docker compose -f docker-compose.yml -f docker-compose.colocated.yml down`
2. 루트: `docker compose down`
3. 이 레포: `docker compose up -d` 후 healthy 대기 (`COMPOSE_FILE`이 없으면 `-f` 두 개를 지정)
4. 루트: `docker compose up -d`

## 주의

- `docker compose down -v`는 쓰지 않습니다. Keycloak 데이터가 지워질 수 있습니다.
- 테마를 바꿨는데 옛 화면이 보이면 `docker exec keycloak sh -c 'rm -rf /opt/keycloak/data/tmp/kc-gzip-cache/*'`로 캐시를 지우고 keycloak을 재시작합니다.
- 서버 주소와 비밀값은 커밋하지 않습니다.
