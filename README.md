# sandol-auth

산돌이의 인증 서버를 운영하는 compose 레포입니다. Keycloak(계정과 토큰), Keycloak DB, auth-relay(챗봇 로그인 중계와 탈퇴 뒤처리)를 `sandol-auth` 프로젝트로 묶어 띄웁니다.

담당자: 미정

## 실행

레포를 받습니다. 서브모듈은 SSH 키가 없어도 받을 수 있는 명령입니다.

```bash
git clone https://github.com/teamSANDOL/sandol-auth && cd sandol-auth
git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init
cp .env.example .env
```

**아직 `docker compose up`을 하면 뜨지 않습니다.** [deploy.md](docs/operations/deploy.md)를 따라 [필요한 파일](docs/operations/deploy.md#필요한-파일)을 준비하고, 배치에 맞는 방법으로 띄웁니다.

## 문서

- [처음 온 사람을 위한 안내](docs/onboarding.md)
- [작업 규칙](docs/conventions.md)
- [문서 목록](docs/README.md)
- [인증 개요](docs/auth/README.md)
- [로그인·탈퇴 흐름](docs/auth/flows.md)
