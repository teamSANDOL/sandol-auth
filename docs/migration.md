# 루트 프로젝트에서 sandol-auth로 이관 (같은 서버)

Keycloak 스택을 루트 compose(`tuk_sandol_team`)에서 이 레포의 독립 프로젝트로 옮기는 절차입니다. 볼륨은 그대로 두고 컨테이너만 바꾸므로 데이터는 이동하지 않습니다.
서버 경로 예: 루트 `~/tuk_sandol_team`, 이 레포 `~/sandol-auth`.

## 예상 다운타임과 사전 공지

- 전환 2단계(루트 Keycloak 삭제)부터 3단계 keycloak healthy까지 **로그인·토큰 갱신 불가**. healthcheck interval이 1m30s라 90초 이상 걸릴 수 있습니다(테스트 서버 실측 약 65초).
- 4단계 루트 `up -d`에서 gateway·meal·kakao-bot 등이 재생성되는 동안 **전체 응답 불가**(같은 서버 전환은 약 30초, 별도 서버 분리 리허설에서는 루트 `up -d`가 약 95초, 롤백 `up -d`가 약 155초였다. gateway 재생성 동안 응답 없음).
- 합계 수 분 안쪽이지만, 이용자가 적은 시간대로 점검 창을 잡고 카카오 채널·공지로 미리 알립니다(아래 사전 준비 0단계).

## 사전 준비

0. **사전 공지**: 점검 시각과 예상 중단(로그인 수 분, 전체 응답 1분 안쪽)을 공지합니다.
0. **엔진 버전**: 이 레포 compose는 healthcheck `start_interval`을 쓰지 않으므로 엔진 버전 제약이 없습니다.
1. 루트 레포를 `git fetch`만 해 둡니다. **`pull`·checkout은 하지 않습니다**(Keycloak 서비스가 제거된 compose가 작업 트리에 들어오면 아래 2단계가 컨테이너 이름이 아니라 서비스 이름이라 실패합니다). 전환 4단계에서 받습니다.
2. 이 레포를 clone하고 서브모듈을 초기화합니다(README 참고).
3. `.env`를 만듭니다. 루트 `.env`에서 `KC_DB_USERNAME`, `KC_DB_PASSWORD`, `KEYCLOAK_ADMIN_USERNAME`, `KEYCLOAK_ADMIN_PASSWORD`, `PG_EXPORTER_PASSWORD`, `SANDOL_DELETION_KEY`, `SANDOL_DELETION_KEY_ID`, `SANDOL_DATA_DIR`, `BACKUP_KEEP`, `KC_PUBLIC_URL`, `KEYCLOAK_EDGE_SUBNET`을 같은 값으로 **복사**합니다(이동 아님: 롤백 기간에는 루트 `.env`의 `KC_DB_*`·`KEYCLOAK_ADMIN_*`·`KC_PUBLIC_URL`·`SANDOL_DELETION_KEY`·`SANDOL_DELETION_KEY_ID`를 지우지 않습니다. 롤백 대상 compose의 db-backup이 `KC_DB_USERNAME:?`로 실패하고 keycloak issuer가 달라집니다). 루트에 `KC_PUBLIC_URL`이 없으면 루트 compose 기본값과 같은 `https://<SERVICE_DOMAIN>/auth`를 넣습니다(값이 다르면 issuer가 바뀌어 전원 재로그인). 분리 전 루트 `.env`에 `KC_PUBLIC_URL`·`KEYCLOAK_EDGE_SUBNET`이 없는 배포가 있으므로, 새 서버 `.env`에는 `KC_PUBLIC_URL=https://<도메인>/auth`를 명시합니다(리허설에서 issuer 불변 확인). `SANDOL_DELETION_KEY`는 `sandol-auth-relay/.env`와 같은 값이어야 합니다. `COMPOSE_PROJECT_NAME`은 복사하지 않습니다.
4. 이름을 확인해 `.env`에 반영합니다: `docker volume ls | grep keycloak`(`KEYCLOAK_DB_VOLUME`, `KEYCLOAK_DATA_VOLUME`), `docker network ls | grep sandol`(`SANDOL_NETWORK_NAME`).
5. `sandol-auth-relay/.env`를 루트의 같은 파일에서 복사합니다. 이 compose는 auth-relay에 `ISSUE_LINK_AUTH_MODE=enforce`를 고정하므로 `SANDOL_KAKAO_BOT__ISSUE_LINK_SECRET`이 kakao-bot `RELAY_ISSUE_LINK_SECRET`과 같은 값으로 들어 있어야 합니다(없거나 다르면 로그인 링크 발급이 401).
   같은 서버 전환에서는 `${SANDOL_DATA_DIR}/auth-relay/deletions`(탈퇴 기록)와 `auth-relay/apple/AuthKey.p8`이 루트와 같은 경로를 그대로 씁니다.
   `.env`에 `COMPOSE_FILE=docker-compose.yml:docker-compose.colocated.yml`(`.env.example` 기본값)이 있는지 확인합니다. 없으면 평범한 `docker compose up -d`가 오버라이드 없이 떠서 keycloak·auth-relay가 루트 네트워크에서 빠집니다. 새 서버 단독 기동 시에는 이 줄을 제거합니다.
6. 전환 전 기준값을 기록합니다: realm 목록, 사용자 수(`select count(*) from user_entity`), issuer(`/auth/realms/Sandori/.well-known/openid-configuration`의 `issuer`). 개인정보는 기록하지 않고 개수만 봅니다.
7. 운영 배포 전 확인: (a) 운영 kakao-bot `.env`의 `AUTH_RELAY_URL`이 사설망 직접(`http://auth-relay:8000/relay`) 또는 공개 HTTPS(`https://<도메인>/relay`)인지, (a-2) kakao-bot 버전: enforce 고정이라 kakao-bot이 issue_login_link 서명(TASK-215, `RELAY_ISSUE_LINK_SECRET`)을 지원해야 한다. `docker exec sandol_kakao_bot_service grep -c RELAY_ISSUE_LINK_SECRET app/config/config.py`가 0이면 분리 전에 kakao-bot부터 올린다(아니면 모든 로그인 링크 발급이 401), (b) kakao-bot `RELAY_ISSUE_LINK_SECRET`과 relay `SANDOL_KAKAO_BOT__ISSUE_LINK_SECRET`이 같은지(값은 출력하지 말고 `sha256sum`으로 비교), (c) 현재 relay 로그에 `issue_login_link auth ok`가 있고 `auth rejected`·`auth failed`가 없는지(`docker logs auth-relay 2>&1 | grep -c 'issue_login_link auth'`).
8. 점검 창 동안 메인 서버 kakao-bot `.env`에 `KC_TOKEN_PURGE_ENABLED=false`를 넣고 kakao-bot을 재시작합니다. issuer 불일치 등으로 `invalid_grant`가 나도 저장된 토큰이 지워지지 않아, 설정만 고치면 복구됩니다. 모든 확인을 마친 뒤 `true`로 되돌리고 다시 재시작합니다(전환·분리 각각, 마지막 단계에 포함).
9. 전환 전 refresh_token을 받아 둡니다(아래 "refresh_token 갱신 확인"의 1단계). 이 파일은 확인이 끝나면 삭제합니다.
10. **이미지 준비·확인**(다운타임 전): 서버에 옛 `sandol-auth-relay:latest`가 있으면 `up -d`가 그 이미지를 그대로 써서 `ISSUE_LINK_AUTH_MODE=enforce`가 무시됩니다(HMAC 검증 코드 없음). 서브모듈에서 빌드하고 확인합니다.
    ```bash
    docker compose build auth-relay
    docker compose pull keycloak-db keycloak postgres-exporter-keycloak db-backup
    # f978409 이상이면 request_signing.py가 있다(옛 이미지는 없음, 테스트 서버에서 확인). 없으면 전환하지 않는다
    docker run --rm --entrypoint sh sandol-auth-relay:latest -c 'test -f /app/app/utils/request_signing.py' && echo RELAY_IMAGE_OK   # .env TAG를 바꿨으면 그 태그
    ```
    빌드는 `sandol-auth-relay:latest` 태그를 덮어쓰지만 실행 중인 루트 auth-relay 컨테이너에는 영향이 없습니다. 3단계 뒤에는 5단계의 "미서명 401"로 다시 확인합니다.

```bash
docker compose -f docker-compose.yml -f docker-compose.colocated.yml config -q   # 이 레포에서. 오류 없어야 함
```

## 전환 (순서 중요)

> 순서 원칙: **sandol-auth가 healthy가 된 뒤에 루트를 `up`합니다.** meal-service는 기동 시 Keycloak에서 서비스 계정을 확인하고 실패하면 종료하며, gateway가 meal-service healthy를 기다리므로 루트 `up`이 중단됩니다.

1. **덤프**: 루트 변경을 적용하기 전에 Keycloak DB를 덤프합니다.
   ```bash
   # 서브셸로 감싸 실패 시 현재 셸이 종료되지 않게 한다(대화형 셸에서 set -e 금지)
   (
     set -euo pipefail
     : "${SANDOL_DATA_DIR:?SANDOL_DATA_DIR 필요}"
     DEST="$SANDOL_DATA_DIR/backups-auth/pre-split"
     mkdir -p "$DEST"
     docker exec keycloak-db sh -c 'pg_dump -U "$POSTGRES_USER" -d keycloak -Fc -f /tmp/pre-split.dump'
     docker cp keycloak-db:/tmp/pre-split.dump "$DEST/keycloak.dump"
     docker exec keycloak-db rm /tmp/pre-split.dump
     # 검증: 목차를 읽을 수 있고 크기가 0이 아니어야 한다
     docker run --rm -v "$DEST:/b:ro" postgres:16-alpine pg_restore -l /b/keycloak.dump | wc -l
     test -s "$DEST/keycloak.dump" && ls -l "$DEST/keycloak.dump"
   ) && echo DUMP_OK || echo DUMP_FAILED
   ```
   실패하면 다음 단계로 넘어가지 않습니다. 롤백에서 쓰는 파일도 이 경로(`$SANDOL_DATA_DIR/backups-auth/pre-split/keycloak.dump`)입니다.
2. **루트의 Keycloak 컨테이너 정지·삭제**(볼륨 유지, `-v` 금지). compose 파일에 의존하지 않도록 컨테이너 이름으로 실행합니다(루트 compose에 keycloak 서비스가 있든 없든 동작).
   ```bash
   docker stop keycloak auth-relay postgres-exporter-keycloak keycloak-db
   docker rm keycloak auth-relay postgres-exporter-keycloak keycloak-db   # docker rm -v, docker volume rm 금지
   docker volume ls | grep keycloak     # 두 볼륨이 남아 있어야 함
   ```
3. **sandol-auth를 colocated로 기동**(사전 준비 10단계의 `RELAY_IMAGE_OK` 확인 후): 컨테이너 이름이 같아 2단계 전에는 충돌합니다. Keycloak이 healthy가 될 때까지 약 1~2분 걸립니다(`db-backup`이 먼저 `keycloak.dump`를 만듭니다).
   ```bash
   cd ~/sandol-auth
   docker compose -f docker-compose.yml -f docker-compose.colocated.yml up -d
   ```
4. **루트 나머지 서비스 재기동**: 루트 변경(Keycloak 서비스·`depends_on` 제거)이 반영된 compose로 올립니다.
   ```bash
   cd ~/tuk_sandol_team
   git pull && git submodule update --init
   docker compose up -d
   ```
5. **확인**
   - 볼륨: `docker inspect keycloak --format '{{range .Mounts}}{{.Name}} {{end}}'`가 기존 볼륨 이름. realm `Sandori`, 사용자 수가 6단계 기준값과 같음.
   - issuer가 기준값과 같음(공개 경로 `/auth/realms/Sandori/.well-known/openid-configuration`).
   - 내부 경로: static-info·meal-service 컨테이너에서 `http://keycloak:8080/auth/realms/Sandori/protocol/openid-connect/certs` 요청 성공.
   - gateway `/relay/health` 200, kakao-bot 컨테이너에서 `http://auth-relay:8000/relay/health` 200.
   - auth-relay 컨테이너 `ISSUE_LINK_AUTH_MODE`가 `enforce`(`docker exec auth-relay printenv ISSUE_LINK_AUTH_MODE`), 공개 `/relay/issue_login_link` 미서명 POST가 401.
   - 테마: `sandol_user_service` 포인터가 루트와 다르면 `docker exec keycloak sh -c 'rm -rf /opt/keycloak/data/tmp/kc-gzip-cache/*'` 후 keycloak 재시작(gzip 캐시는 `keycloak_data` 볼륨에 남아 옛 CSS가 나감).
   - 백업: `$SANDOL_DATA_DIR/backups-auth/<타임스탬프>/keycloak.dump` 생성, `sandol-auth-db-backup` 컨테이너 `Exited (0)`.
   - Prometheus에서 `up{db="keycloak"}` = 1.
   - 전환 전에 받아 둔 테스트 계정 refresh_token(offline·online 각각)으로 갱신 → 둘 다 HTTP 200, 새 access_token의 `iss`가 공개 issuer와 같음("refresh_token 갱신 확인" 2단계). 실패하면 kakao-bot `KC_TOKEN_PURGE_ENABLED=false` 상태에서 원인을 고친다.
6. **마무리**: 확인이 끝나면 kakao-bot `.env`의 `KC_TOKEN_PURGE_ENABLED`를 `true`로 되돌리고 kakao-bot을 재시작하며, 테스트 계정·client·토큰 파일을 지웁니다.

## 롤백

문제가 있으면 sandol-auth를 내리고 루트의 이전 compose로 되돌립니다. 볼륨은 그대로이므로 데이터 손실이 없습니다. 루트 `.env`에 `KC_DB_*`·`KEYCLOAK_ADMIN_*`·`KC_PUBLIC_URL`·`SANDOL_DELETION_KEY`·`SANDOL_DELETION_KEY_ID`가 남아 있어야 합니다(없으면 이전 compose의 db-backup이 실패해 Keycloak이 뜨지 않음). 테스트 서버에서 이 절차로 수동 개입 없이 복귀를 확인했습니다.

```bash
cd ~/sandol-auth
docker compose -f docker-compose.yml -f docker-compose.colocated.yml down      # -v 금지
cd ~/tuk_sandol_team
git checkout <롤백 대상 커밋>              # Keycloak 서비스가 있는 docker-compose.yml(아래 설명)
git submodule update --init
docker compose up -d
```

**롤백 대상 커밋**: 루트 main에서 이 분리 PR(TASK-185) 병합 직전 커밋입니다. 루트에서 `git fetch origin && git log --oneline --first-parent -5 origin/main`으로 분리 PR 병합 커밋을 찾고 그 부모(`git rev-parse <분리 PR 병합 커밋>^1`)를 씁니다. 분리 PR이 아직 병합 전이면 `origin/main` 자체가 대상입니다. 이 커밋에는 amqp healthcheck TCP 점검(TASK-195, 루트 #90)이 이미 들어 있어 부하 중에도 `up -d`가 amqp unhealthy로 중단되지 않습니다. 대상 커밋의 `docker-compose.yml`에 `keycloak:` 서비스가 있는지(`git show <대상>:docker-compose.yml | grep -c '^  keycloak:'`가 1) 확인합니다.

이후 위 5단계 확인 항목을 같은 방식으로 확인합니다. DB가 손상된 경우에만 `$SANDOL_DATA_DIR/backups-auth/pre-split/keycloak.dump`로 복원합니다(`pg_restore --clean --if-exists`).

## 알아둘 점

- healthcheck 기동 속도(TASK-195): Docker는 첫 검사를 `interval` 뒤에 실행한다. keycloak(1m30s)·auth-relay(60s)는 기동 후 각각 90초·60초가 지나야 healthy가 돼 `up -d`가 길어졌다. `start_interval`은 Docker 25 미만 호환을 위해 쓰지 않으므로 healthy 판정은 위 `interval` 주기를 따른다. 이관 이전 루트 compose의 keycloak은 그대로라 롤백 `up -d`는 약 2~3분 걸리지만 실패는 아니다.
- `docker compose up`은 `db-backup`을 매번 다시 실행해 덤프를 한 벌 더 만듭니다(보관 개수 초과분은 삭제).
- gateway는 이름으로 keycloak·auth-relay를 찾습니다. 3단계에서 컨테이너가 새로 만들어져도 gateway 재시작 없이 응답했습니다(테스트 서버).
- 루트 compose에서 볼륨 정의를 지워도 실제 볼륨은 삭제되지 않습니다(테스트 서버에서 전환 후에도 볼륨 유지 확인). sandol-auth에서 `down -v`는 하지 않습니다.
- 루트 `config/monitoring/targets/keycloak.yml`(file_sd)의 `postgres-exporter-keycloak:9187`은 colocated에서 `sandol_network`로 풀립니다. Keycloak을 다른 서버로 옮기면 이 파일의 target만 바꿉니다(prometheus 재시작 불필요).
- 로그·컨테이너 지표: colocated에서는 루트 alloy가 docker.sock으로 `sandol-auth` 프로젝트 컨테이너도 수집합니다(`sandol-log-manager` config.alloy의 프로젝트 필터에 포함). 별도 서버로 분리하면 이 레포의 alloy(profile `standalone`)를 켜서 그 서버의 sandol-auth 로그·cAdvisor 지표를 `LOKI_URL`·`PROMETHEUS_REMOTE_WRITE_URL`로 메인 서버에 보냅니다(아래 분리 설정 표). colocated에서 켜면 루트 alloy와 같은 로그가 두 번 들어가므로 켜지 않습니다. 확인: 메인 Loki에서 `{project="sandol-auth", collector="sandol-auth"}`.
- colocated 구성에서는 이 프로젝트 컨테이너가 루트 `sandol_network`에 붙어 있어 루트에서 `docker compose down`을 하면 네트워크 삭제에서 실패합니다. 루트를 내려야 하면 ① 이 레포 `docker compose -f docker-compose.yml -f docker-compose.colocated.yml down`(`-v` 금지) → ② 루트 `down` → ③ 이 레포 `up -d`(healthy 대기) → ④ 루트 `up -d` 순서입니다(meal-service가 기동 시 Keycloak을 확인).
- 새 서버로 옮길 때: 아래 "새 서버로 이전(덤프 → 복원 → 기동)"과 "별도 서버로 분리할 때 설정"을 따릅니다.

## 별도 서버로 분리할 때 설정 (TASK-186)

바꿀 값 한 표(`<인증IP>` = 인증 서버의 사설 IP, `<메인IP>` = 메인 서버의 사설 IP).

| 서버 | 파일 | 변수 | 값 |
| --- | --- | --- | --- |
| 인증 | sandol-auth `.env` | `COMPOSE_FILE` | 줄 제거(colocated 오버라이드 해제) |
| 인증 | sandol-auth `.env` | `AUTH_BIND_ADDR` | `<인증IP>` (8080·8000·9187 publish 주소) |
| 인증 | sandol-auth `.env` | `KEYCLOAK_EDGE_SUBNET` | `<메인IP>/32` (= `KC_PROXY_TRUSTED_ADDRESSES`, 아래 출발지 확인 필수) |
| 인증 | sandol-auth `.env` | `KC_PUBLIC_URL` | 그대로(issuer 불변) |
| 메인 | 루트 `.env` | `KEYCLOAK_UPSTREAM` | `<인증IP>:8080` |
| 메인 | 루트 `.env` | `AUTH_RELAY_UPSTREAM` | `<인증IP>:8000` |
| 메인 | 루트 `.env` | `KC_INTERNAL_URL` | `http://<인증IP>:8080/auth` (static-info·meal 내부 호출) |
| 메인 | kakao-bot `.env` | `AUTH_RELAY_URL` | 사설망 직접(`http://<인증IP>:8000/relay`) 또는 공개 HTTPS(`https://<인증 도메인>/relay`, 서명 필수: kakao-bot `RELAY_ISSUE_LINK_SECRET` = relay `SANDOL_KAKAO_BOT__ISSUE_LINK_SECRET`, relay `ISSUE_LINK_AUTH_MODE=enforce`는 compose에 고정) |
| 인증 | sandol-auth `.env` | `COMPOSE_PROFILES` | `standalone` (alloy 켜기) |
| 인증 | sandol-auth `.env` | `LOKI_URL`, `PROMETHEUS_REMOTE_WRITE_URL` | `http://<메인IP>:3100/loki/api/v1/push`, `http://<메인IP>:9090/api/v1/write` |
| 메인 | 루트 compose | loki 3100·prometheus 9090 | 인증 서버에서 닿게 publish(방화벽은 `<인증IP>`만 허용). 현재 루트 compose는 publish하지 않음. 예시는 아래 "메인 서버 loki·prometheus 공개" |
| 메인 | 루트 `config/monitoring/targets/keycloak.yml` | exporter target | `postgres-exporter-keycloak:9187` → `<인증IP>:9187` |

방화벽(인증 서버): 8080·8000·9187은 **메인 서버 IP만 허용**. 9000(관리·health)과 DB 5432는 publish하지 않으며 열지 않는다.
Proxmox CT라면 **CT net0에 `firewall=1`이 있는지 먼저 확인**하고(`.fw` 파일만으로는 적용되지 않으며, CT 생성 스크립트가 켜지 않을 수 있다) 켠 뒤 `/etc/pve/firewall/<VMID>.fw`에 `policy_in: DROP`, `IN ACCEPT -source <메인IP> -p tcp -dport 8080,8000,9187`, 관리 접속용 `IN ACCEPT ... -dport 22`(SSH 중계 주소), `IN ACCEPT -p icmp`를 둔다. 22를 빼면 접속이 끊기므로 먼저 허용 주소를 확인한다. 다른 LAN 주소에서 8080이 막히는지도 확인한다(테스트에서 메인 서버만 통과, Proxmox 호스트 등 다른 주소는 차단 확인).
### 메인 서버 loki·prometheus 공개 (alloy 전송용)

루트 compose에 없으므로 임시 `docker-compose.override.yml`로 publish합니다: loki `"<메인IP>:3100:3100"`, prometheus `"<메인IP>:9090:9090"`.
출발지 제한은 DOCKER-USER에서 **외부 인터페이스를 지정**합니다(9090도 같은 방식).

```bash
iptables -I DOCKER-USER -i <외부 NIC> -p tcp -m conntrack --ctorigdstport 3100 ! -s <인증IP> -j DROP
```

`-i`를 빼면 컨테이너 간 트래픽(루트 alloy → loki·prometheus)까지 막혀 루트 로그·지표 전송이 실패합니다(리허설에서 발생 후 수정).
확인: 메인 Loki `{project="sandol-auth", collector="sandol-auth"}`, Prometheus `count by (job)({collector="sandol-auth"})`(cAdvisor).

메인 서버 반영 후 gateway·static-info·meal·kakao-bot·prometheus를 재시작(또는 reload)한다.

출발지 IP 확인(`/32` 전에 필수): 두 서버 사이에 NAT·터널(Cloudflare Tunnel, WireGuard 등)이 있으면 Keycloak이 보는 gateway의 출발지가 `<메인IP>`가 아닐 수 있다. 메인 서버에서 `curl -s -o /dev/null http://<인증IP>:8080/auth/realms/Sandori/.well-known/openid-configuration`을 한 번 호출한 뒤 인증 서버에서 실제 출발지를 본다.
```bash
sudo tcpdump -ni any 'tcp dst port 8080 and tcp[tcpflags] & tcp-syn != 0' -c 3   # 위 curl을 보내는 동안 실행(없으면 apt install tcpdump). ss는 연결이 이미 닫혀 비어 있기 쉽다
docker compose logs --since 2m keycloak | grep -i -E 'forwarded|proxy' | head   # trusted 아니면 경고
```
여기서 보인 주소(NAT 뒤라면 NAT 장비 주소)를 `/32`로 쓴다. 첫 기동 때는 기본값(신뢰 안 됨)이므로, 값을 `.env`에 넣은 뒤 `docker compose up -d`로 keycloak을 다시 만든다. 틀리면 Keycloak이 X-Forwarded-*를 무시한다. 다만 `KC_HOSTNAME`이 전체 URL이라 **issuer는 신뢰 여부와 무관하게 바뀌지 않아** `.well-known`의 `issuer`로는 구분되지 않는다(테스트 서버에서 확인). 구분은 Keycloak에 직접 `X-Forwarded-Proto: https` 헤더를 붙여 `/auth/realms/Sandori/protocol/openid-connect/auth?client_id=<client>&response_type=code&scope=openid&code_challenge=<S256 값>&code_challenge_method=S256&redirect_uri=<등록된 URI>`를 호출하고 응답 `Set-Cookie`에 `Secure;SameSite=None`이 붙는지로 한다(신뢰되지 않으면 `Secure`가 없다). Keycloak 로그에 `forwarded|proxy|trusted` 경고가 없어야 한다.

기동 후 확인(인증 서버, 변수 없이): `docker compose exec auth-relay curl -fsS http://localhost:8000/relay/health`, `ss -ltn | grep -E ':(8080|8000|9187)\b'`로 바인딩 주소가 `<인증IP>`(또는 기본 `127.0.0.1`)인지 본다.
메인 서버 확인: `curl -fsS http://<인증IP>:8000/relay/health`, 공개 `/auth/realms/Sandori/.well-known/openid-configuration`·`/relay/health` 200, 공개 `/relay/issue_login_link` 미서명 요청 401, kakao-bot 컨테이너에서 `AUTH_RELAY_URL`의 `/issue_login_link`가 405/422로 도달.

## refresh_token 갱신 확인 (전환·분리 공통)

저장된 refresh_token(특히 `offline_access`)이 재로그인 없이 갱신되는지 **테스트 계정**으로 확인합니다(실제 사용자 토큰은 쓰지 않습니다). `$KC`는 확인할 Keycloak 앞단(공개 `https://<도메인>` 또는 메인 서버 gateway)입니다. 값은 출력하지 않고 파일(권한 600)에만 둡니다.

1. **전환·이전 전**, 기존 Keycloak에서 임시 client·사용자를 만들고 토큰을 받아 둡니다.
   ```bash
   kc(){ docker exec keycloak /opt/keycloak/bin/kcadm.sh "$@"; }
   # 관리자 로그인: kcadm.sh config credentials --server http://localhost:8080/auth --realm master --user <관리자> --password <...>
   kc create clients -r Sandori -s clientId=tmp-split-test-client -s publicClient=true -s directAccessGrantsEnabled=true -s standardFlowEnabled=false -s enabled=true
   kc create users -r Sandori -s username=tmp-split-test-user -s enabled=true -s emailVerified=true -s email=tmp-split-test@example.invalid -s 'attributes.fullname=tmp split'
   kc set-password -r Sandori --username tmp-split-test-user --new-password "<임시 비밀번호>"
   umask 177
   for S in 'openid offline_access:offline' 'openid:online'; do
     curl -s "$KC/auth/realms/Sandori/protocol/openid-connect/token" -d grant_type=password -d client_id=tmp-split-test-client \
       -d username=tmp-split-test-user --data-urlencode "password=<임시 비밀번호>" --data-urlencode "scope=${S%%:*}" \
       | python3 -c 'import sys,json;print(json.load(sys.stdin)["refresh_token"],end="")' > rt-${S##*:}.txt
   done
   ```
   - online refresh_token은 발급 30분 뒤(`exp`-`iat`) 만료된다. 이전·롤백 확인이 30분을 넘기면 `invalid_grant: Token is not active`가 나오며 이는 이전 실패가 아니다. 확인 직전(30분 안)에 online 토큰을 새로 발급해 쓴다. offline 토큰은 영향 없다.
   - realm의 user profile에서 `fullname`이 필수라 속성을 줘야 합니다(없으면 `error-user-attribute-required`). 다른 필수 속성이 있으면 `kc get users/profile -r Sandori`로 확인합니다.
   - `offline_access`가 client 기본 scope에 있으면 online 요청도 Offline 토큰이 나옵니다. client의 default-client-scopes에서 `offline_access`를 빼 optional로 옮깁니다(`kc delete clients/<id>/default-client-scopes/<scopeId>`, `kc update clients/<id>/optional-client-scopes/<scopeId>`).
   - 기존 `.env`의 관리자 비밀번호가 `Invalid user credentials`이면(기존 realm에선 부트스트랩 값이 무시됨) 임시 관리자를 만듭니다: `docker exec -e KC_HTTP_MANAGEMENT_PORT=9001 -e P=<pw> keycloak sh -c '/opt/keycloak/bin/kc.sh bootstrap-admin user --username tmp-split-admin --password:env P --no-prompt'`(관리 포트 9000이 이미 쓰여 `9001` 필요). 이 계정도 마지막에 삭제합니다.
2. **전환·이전 후**, 같은 파일로 갱신합니다. HTTP 200과 `iss`가 공개 issuer와 같아야 하고, 갱신된 토큰은 파일에 다시 저장합니다.
   ```bash
   for T in offline online; do
     curl -s -o /tmp/r.json -w "$T http=%{http_code} " "$KC/auth/realms/Sandori/protocol/openid-connect/token" \
       -d grant_type=refresh_token -d client_id=tmp-split-test-client --data-urlencode "refresh_token=$(cat rt-$T.txt)"
     python3 -c 'import json,base64;j=json.load(open("/tmp/r.json"));p=j["access_token"].split(".")[1];p+="="*(-len(p)%4);print("iss",json.loads(base64.urlsafe_b64decode(p))["iss"]) if "access_token" in j else print("error",j.get("error"))'
   done; rm -f /tmp/r.json
   ```
3. **정리**: 임시 사용자·client(·임시 관리자)를 `kc delete users/<id> -r Sandori`, `kc delete clients/<id> -r Sandori`(관리자는 `-r master`; `-q username=`은 부분 일치라 `tmp-split-admin`이 `tmp-split-admin2`도 반환하므로 id를 확인하고 하나씩 지운다)로 지우고, 사용자 수(`select count(*) from user_entity`)가 전과 같은지 봅니다. `rt-*.txt`는 삭제합니다.

테스트 서버 결과: 같은 서버 전환(단계 A)과 덤프·복원 이전(단계 B)에서 offline·online 모두 갱신 200, `iss` 불변이었습니다(issuer·`KC_PUBLIC_URL`이 같고 DB의 realm·키·세션이 그대로 복원되기 때문). 기존 서버로 롤백한 뒤에도 같은 토큰이 200이었습니다.

## 새 서버로 이전 (덤프 → 복원 → 기동)

**이전 준비물(복사·준비 목록)**: `.env`(`SANDOL_DELETION_KEY`·`SANDOL_DELETION_KEY_ID` 포함, 값은 `sandol-auth-relay/.env`와 같아야 함), `sandol-auth-relay/.env`, `${SANDOL_DATA_DIR}/auth-relay/clients.json`, Apple `AuthKey.p8`(`${SANDOL_DATA_DIR}/auth-relay/apple/AuthKey.p8`, root 600), auth-relay 탈퇴 기록 디렉터리 `${SANDOL_DATA_DIR}/auth-relay/deletions`(복사하지 않으면 미완료 탈퇴 기록이 유실됨), Keycloak 덤프. 키·`.p8`은 사설망으로만 전송하고 전송 후 양쪽 임시 사본을 삭제합니다. `SANDOL_DELETION_KEY`가 다르면 복사한 탈퇴 기록을 복호화하지 못합니다.

테스트 서버에서 임시 볼륨으로 모의한 순서입니다. **덤프 전에 Keycloak을 먼저 정지**합니다(쓰기 중 덤프 방지). 기존 서버 `sandol-auth` 디렉터리 기준:

```bash
# 1) 기존 서버: Keycloak 정지 → 덤프 (keycloak-db는 켜 둠)
#    기존 서버가 아직 루트 compose로 Keycloak을 돌리는 중(분리 전)이면 compose 파일에 의존하지 않고 이름으로 정지한다:
#    docker stop keycloak auth-relay postgres-exporter-keycloak   (덤프 뒤 docker stop keycloak-db)
docker compose stop keycloak auth-relay postgres-exporter-keycloak
docker exec keycloak-db sh -c 'pg_dump -U "$POSTGRES_USER" -d keycloak -Fc -f /tmp/move.dump'
docker cp keycloak-db:/tmp/move.dump ./keycloak-move.dump && docker exec keycloak-db rm /tmp/move.dump
chmod 600 keycloak-move.dump
scp keycloak-move.dump <새 서버>:~/sandol-auth/        # 사설망으로, 전송 후 양쪽 사본 삭제 계획

# 2) 새 서버: 레포 clone·서브모듈·.env(단독: COMPOSE_FILE 줄 없음, AUTH_BIND_ADDR, KEYCLOAK_EDGE_SUBNET)·sandol-auth-relay/.env 준비
#    + clients.json을 `${SANDOL_DATA_DIR}/auth-relay/clients.json`에 복사(없으면 auth-relay 마운트 실패)
#    + deletions 디렉터리·apple/AuthKey.p8도 같은 `auth-relay/` 아래에 복사(위 이전 준비물)
#    + 이미지: 공개 이미지는 `docker compose pull keycloak-db keycloak postgres-exporter-keycloak`,
#      auth-relay는 새 서버에서 서브모듈로 `docker compose build auth-relay` 후 `RELAY_IMAGE_OK`를 확인한다(기존 서버 이미지는 서브모듈 포인터와 다른 커밋일 수 있다).
#      소스를 Windows에서 묶어 옮길 때는 `git -c core.autocrlf=false archive`를 쓴다(CRLF 방지). 이미지를 옮겨야 하면 기존 서버에서 `docker save sandol-auth-relay:latest | gzip | ssh <새 서버> 'gunzip | docker load'`
#      (KEYCLOAK_EDGE_SUBNET은 출발지 확인 전이라 기본값으로 두고, 메인 서버 값 변경 뒤 확인한 `/32`로 바꿔 `docker compose up -d`를 다시 실행)
docker compose up -d keycloak-db            # 빈 볼륨이 생기고 DB가 healthy 될 때까지 대기
docker cp keycloak-move.dump keycloak-db:/tmp/restore.dump
docker exec keycloak-db sh -c 'pg_restore -U "$POSTGRES_USER" -d keycloak --clean --if-exists --exit-on-error /tmp/restore.dump; echo exit=$?'
docker exec keycloak-db rm /tmp/restore.dump
docker exec keycloak-db sh -c 'psql -U "$POSTGRES_USER" -d keycloak -tAc "select count(*) from user_entity"'   # 기존 서버 값과 같아야 함
bash scripts/create-pg-exporter-role.sh     # exporter 롤은 덤프에 없다(아래 주의). 빠지면 pg_up 0

# 3) 새 서버: 전체 기동 (db-backup → keycloak → auth-relay → exporter)
docker compose up -d
# keycloak healthy(1~2분) 대기 후 위 "refresh_token 갱신 확인" 2단계, 메인 서버 값 변경(분리 표)
```

테스트에서 확인한 점(막힌 곳 없음, 아래는 주의):
- `pg_restore --clean --if-exists --exit-on-error`가 빈 DB에서 오류 없이 exit 0이었고, 롤·소유자는 `KC_DB_USERNAME`을 새 `.env`에서 기존과 같게 두면 문제없었습니다(덤프는 소유자를 이 계정으로 기록).
- `keycloak_data` 볼륨은 새 빈 볼륨으로 충분했습니다(`transaction-logs`만 생성). 이전할 필요 없음.
- 사용자 세션(online)·offline 세션도 DB에 있어 그대로 이어졌습니다.
- **exporter는 복원 후 `pg_up 0`**입니다. `sandol_exporter` 롤은 클러스터 단위라 DB 덤프에 없으므로 새 DB에서 `scripts/create-pg-exporter-role.sh`를 실행해야 합니다. 같은 이유로 `PG_EXPORTER_PASSWORD`를 새 `.env`에 넣습니다.
- 확장(extension)은 사용하지 않아 복원 문제가 없었습니다.
- 별도 CT(2코어·4GB) 리허설(TASK-196): 복원 후 keycloak은 약 30초에 healthy, 공개 issuer 불변, static-info·meal의 JWKS·토큰 검증, gateway `/relay/health`, 공개 `/relay/issue_login_link` 404(당시 gateway 차단 구성, 현재는 HMAC enforce로 미서명 401), kakao-bot→relay 422, 전환 전 offline·online refresh_token 갱신 200, `up{db="keycloak"}`=1을 확인했고 롤백 후 사용자 수가 같았다.

**분리 전 서버(루트 compose)에서 바로 새 서버로 간 경우의 롤백**: 루트 `.env`·kakao-bot `.env`를 백업에서 되돌리고 `git checkout -- config/monitoring/targets/keycloak.yml` → 롤백 대상 커밋 checkout → 루트에서 `docker compose up -d` 한 번(compose가 keycloak healthy 후 meal·gateway 순서로 올림) → 새 서버 `docker compose down`(`-v` 금지). 새 서버에서 탈퇴 요청을 받았다면 `down` 전에 새 서버 auth-relay를 정지한 뒤 `${SANDOL_DATA_DIR}/auth-relay/deletions`를 기존 서버로 되돌려 복사합니다(기존 서버 relay도 복사 전 정지, 복사 후 기동). 리허설에서 수동 개입 없이 복귀했고 사용자 수·사용자 목록 해시가 전과 같았다.

**롤백(이전 실패 시)**: 실행 순서는 **② → ① → ③**입니다. 기존 서버 Keycloak이 먼저 healthy여야 ①에서 재생성되는 meal-service(기동 시 Keycloak 확인 후 실패하면 종료)·gateway가 올라옵니다(테스트 서버에서 이 순서로 확인). ① 메인 서버 변수를 원복합니다(`KEYCLOAK_UPSTREAM`·`AUTH_RELAY_UPSTREAM`·`KC_INTERNAL_URL`·kakao-bot `AUTH_RELAY_URL`·prometheus target을 기본값으로, gateway·static-info·meal·kakao-bot·prometheus 재시작). `config/monitoring/targets/keycloak.yml`은 추적 파일이므로 `git checkout -- <파일>`로 되돌리고, 백업을 `cp`로 되돌릴 때 파일 권한(644)이 바뀌면 prometheus가 `permission denied`로 재시작을 반복하니 확인한다. kakao-bot의 `KC_TOKEN_PURGE_ENABLED=false`도 확인 후 되돌린다. ② 기존 서버에서 `docker compose up -d`로 sandol-auth를 다시 기동합니다(원래 볼륨을 쓰므로 기존 토큰 그대로 유효, 이전 도중 기존 서버가 쓰기를 받았다면 그 이후 변경은 새 서버에 없음). ③ 새 서버의 sandol-auth는 `docker compose down`(`-v` 금지). 단 ② 전에 새 서버 auth-relay를 먼저 정지하고, 새 서버 `${SANDOL_DATA_DIR}/auth-relay/deletions`의 기록을 기존 서버의 같은 경로로 복사합니다(기존 서버 relay는 복사 전 정지, 복사 후 기동). 이전 뒤 받은 탈퇴 기록이 유실되지 않게 하기 위함입니다. 새 서버가 이미 쓰기를 받았다면(로그인 등) 롤백 시 그만큼 기존 서버 DB와 어긋나므로, 이전은 기존 서버 정지 후 바로 전환하고 문제 시 즉시 롤백합니다.
