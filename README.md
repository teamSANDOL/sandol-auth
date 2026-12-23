# sandol-auth

산돌이의 인증 서버를 운영하는 compose 레포입니다. Keycloak(계정과 토큰), Keycloak DB, auth-relay(챗봇 로그인 중계와 탈퇴 뒤처리)를 `sandol-auth` 프로젝트로 묶어 띄웁니다.

담당자: 미정

## 실행

별도 서버에서 단독으로 띄우는 가장 짧은 방법입니다.

```bash
git clone https://github.com/teamSANDOL/sandol-auth && cd sandol-auth
git submodule update --init
cp .env.example .env    # 값을 채우고 COMPOSE_FILE 줄은 지웁니다
docker compose up -d
```

`up` 전에 auth-relay 설정 파일도 필요합니다. 필요한 파일, 같은 서버에서 띄우는 방법, 주의할 점은 [deploy.md](docs/operations/deploy.md)를 봅니다.

## 문서

- [문서 목록](docs/README.md)
- [인증 개요](docs/auth/README.md)
- [로그인·탈퇴 흐름](docs/auth/flows.md)
