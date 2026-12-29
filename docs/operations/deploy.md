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

`docker compose` 명령에는 컨테이너 이름이 아니라 서비스 이름을 씁니다. 둘이 다른 것은 `db-backup`(`sandol-auth-db-backup`)과 `alloy`(`sandol-auth-alloy`)입니다.

기동 순서는 다음과 같습니다.

1. `keycloak-db`가 healthy가 됩니다.
2. DB 백업이 성공합니다. 실패하면 Keycloak은 뜨지 않습니다.
3. `keycloak`이 healthy가 됩니다. 1~2분 걸릴 수 있습니다.
4. `auth-relay`가 뜹니다.

8080, 8000, 9187 포트는 `AUTH_BIND_ADDR`(기본 루프백)에만 엽니다. Keycloak 관리 포트 9000과 DB 포트는 열지 않습니다.

## 두 가지 배치

| 항목 | 별도 서버 (기본 compose만) | 같은 서버 (colocated 파일 추가) |
| --- | --- | --- |
| 다른 서비스와의 연결 | 메인 서버에서 인증 서버의 포트로 접속 | 루트 프로젝트(다른 서비스를 띄우는 `tuk_sandol_team` compose)의 Docker 네트워크를 함께 사용 |
| Keycloak 볼륨 | 없으면 새로 만듭니다(빈 Keycloak) | 기존 볼륨이 없으면 오류로 멈춥니다 |
| `AUTH_BIND_ADDR` | 메인 서버가 닿는 주소 | 기본값(루프백) |
| alloy | 켭니다 | 켜지 않습니다(루트가 이미 수집) |

```mermaid
flowchart LR
    U[사용자] -->|HTTPS| NPM[NPM 리버스 프록시]
    subgraph MAIN[메인 서버 tuk_sandol_team]
        GW[게이트웨이]
        BOT[챗봇 서버]
    end
    NPM --> GW
    BOT --> RL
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

그림은 별도 서버 배치입니다. 같은 서버 배치에서는 두 묶음이 한 서버의 Docker 네트워크로 이어집니다.

별도 서버에서 챗봇 서버는 인증 서버의 주소나 공개 HTTPS 경로로 접속합니다.

### `auth.handol.app`이 Keycloak에 닿는 길

NPM은 `auth.handol.app`을 인증 서버로 바로 보내지 않습니다. 경로 앞에 `/auth/`를 붙여 메인 서버의 게이트웨이로 보내고, 게이트웨이가 `KEYCLOAK_UPSTREAM`의 Keycloak으로 넘깁니다. 메인 서버의 게이트웨이가 멈추면 로그인도 멈춥니다.

```text
auth.handol.app/realms/Handol
  -> NPM (/auth/를 앞에 붙임)
  -> 게이트웨이 /auth/realms/Handol
  -> Keycloak /auth/realms/Handol
```

`/auth`는 Keycloak의 기준 경로(`KC_HTTP_RELATIVE_PATH`)입니다. 공개 주소에는 쓰지 않지만 게이트웨이와 내부 주소에서는 씁니다.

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

`.env`의 값은 `.env.example`의 설명을 봅니다. `KC_PUBLIC_URL`과 `KC_REALM`은 기본값이 옛 값이므로 반드시 [운영 값](../auth/README.md#issuer)으로 설정합니다. 그 밖에 다음이 필요합니다.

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

- 볼륨이 없으면 **빈 Keycloak**이 만들어집니다. [새 Keycloak 준비](#새-keycloak-준비)가 필요합니다. 기존 데이터가 있으면 [덤프로 복원](backup.md#덤프로-되돌리기)합니다.
- 8080·8000·9187 포트는 메인 서버에서만 접속할 수 있게 방화벽을 설정합니다. 공개하면 안 됩니다.

### 메인 서버에서 맞출 값

| 파일 | 변수 | 값 |
| --- | --- | --- |
| 루트 `.env` | `KEYCLOAK_UPSTREAM` | `<인증IP>:8080` |
| 루트 `.env` | `AUTH_RELAY_UPSTREAM` | `<인증IP>:8000` |
| 루트 `.env` | `KC_INTERNAL_URL` | `http://<인증IP>:8080/auth` |
| 루트 `.env` | `BFF_INTERNAL_ALLOWED_IPS` (handol-bff를 쓸 때) | `<인증IP>` |
| 챗봇 서버 `.env` | `AUTH_RELAY_URL` | `http://<인증IP>:8000/relay` 또는 공개 HTTPS의 `/relay` |
| 루트 compose | loki 3100, prometheus 9090 | `<인증IP>`만 접속하도록 공개 |
| 루트 `config/monitoring/targets/keycloak.yml` | exporter target | `<인증IP>:9187` |

handol-bff를 쓰면 `sandol-auth-relay/.env`의 `HANDOL_BFF_INTERNAL_URL`에 메인 서버 게이트웨이의 `/bff` 주소를 넣습니다. NPM을 거치지 않는 주소여야 합니다.

## 바뀐 `.env` 반영

`docker compose up -d <서비스>`로 컨테이너를 다시 만듭니다. `docker compose restart`는 바뀐 값을 읽지 않습니다.

## 새 Keycloak 준비

빈 Keycloak에는 이 서비스의 realm과 client, 카카오·Apple 로그인 설정이 없습니다.

- 기존 데이터가 있으면 [덤프로 복원](backup.md#덤프로-되돌리기)합니다. 설정도 함께 돌아옵니다.
- 처음부터 설정하는 절차는 정해지지 않았습니다. auth-relay에 필요한 설정은 [운영 확인 목록](https://github.com/teamSANDOL/sandol-auth-relay/blob/main/docs/operations.md#운영-확인-목록)에 있습니다.

## 같은 서버에서 기동

루트가 만든 네트워크와 기존 Keycloak 볼륨이 있어야 합니다. 볼륨은 지금 루트 compose가 만들지 않습니다. 실제 이름은 `docker network ls`, `docker volume ls`로 확인해 `.env`에 맞춥니다.

이 폴더의 `docker compose` 명령은 `.env`에 `COMPOSE_FILE` 줄이 있다고 봅니다(`.env.example`의 기본값). 없으면 명령마다 `docker compose -f docker-compose.yml -f docker-compose.colocated.yml`로 시작합니다.

1. 루트 네트워크가 없으면 루트에서 `docker compose up --no-start`를 먼저 실행합니다. 네트워크와 컨테이너를 만들기만 합니다.
2. 이 레포를 올립니다: `docker compose up -d`
3. Keycloak이 healthy가 된 뒤 루트를 올립니다: `docker compose up -d`

## 루트를 내려야 할 때

이 레포의 컨테이너가 루트 네트워크를 쓰고, 그 네트워크는 루트의 `down`에서 지워집니다. 다음 순서를 지킵니다.

1. 이 레포: `docker compose down`
2. 루트: `docker compose down`
3. 루트: `docker compose up --no-start` (네트워크와 컨테이너를 만들기만 합니다. 빠뜨리면 다음 단계가 네트워크를 찾지 못해 멈춥니다)
4. 이 레포: `docker compose up -d` 후 Keycloak이 healthy가 될 때까지 대기
5. 루트: `docker compose up -d`

## auth-relay 갱신

서브모듈을 받은 뒤 이미지를 다시 빌드해야 합니다. 빌드하지 않으면 옛 이미지로 뜹니다.

```bash
git pull
git submodule update --init
docker compose build auth-relay
docker compose up -d auth-relay
```

`sandol_user_service`도 바뀌었으면 `docker compose up -d --force-recreate keycloak`으로 Keycloak도 다시 만듭니다. 그동안 로그인할 수 없습니다.

## 주의

- `docker compose down -v`는 쓰지 않습니다. Keycloak 데이터가 지워질 수 있습니다.
- 테마를 바꿨는데 옛 화면이 보이면 `docker exec keycloak sh -c 'rm -rf /opt/keycloak/data/tmp/kc-gzip-cache/*'`로 캐시를 지우고 keycloak을 재시작합니다.
- 서버 주소와 비밀값은 커밋하지 않습니다.
