# AuraProject: 게임 가격 비교·추천 서비스

판매처마다 다른 게임 가격을 모아 보여 주고, Steam 플레이 기록과 취향 태그로 게임을 추천하는 웹 서비스입니다. AWS EC2에 올려 실제 도메인으로 약 3개월간 운영했습니다.

| | |
|---|---|
| 기간 | 2025.10 ~ 2026.06 (발표 후 서버를 내려 지금은 접속할 수 없습니다) |
| 인원 | 대학교 졸업작품, 3인 팀 |
| 김주한 (팀장) | 설계, 백엔드, 외부 API 연동과 데이터 수집, 서버 구성과 배포, 장애 대응 |
| 문서 | [API 명세](docs/API.md) · [DB 명세](docs/DATABASE.md) · [추천 알고리즘과 데이터 수집](docs/RECOMMENDATION.md) |

## 서버 구성

```mermaid
flowchart TB
    User([사용자 브라우저])

    subgraph EC2["AWS EC2 · Docker Compose"]
        Nginx["Nginx<br/>리버스 프록시 · HTTPS"]
        Certbot["Certbot<br/>인증서 자동 갱신"]
        FE["Frontend<br/>React 빌드 → Nginx 정적 서빙"]
        BE["Backend<br/>Node.js · Express"]
        Cache[("In-Memory<br/>TTL Cache")]
    end

    DB[("MongoDB Atlas")]

    subgraph GHA["GitHub Actions"]
        CD["deploy.yml<br/>main push → SSH 배포"]
        Pipe["collector.yml<br/>정기 데이터 수집"]
    end

    subgraph EXT["외부 데이터 소스"]
        Steam["Steam API / SteamSpy"]
        ITAD["IsThereAnyDeal<br/>가격"]
        Stream["Twitch · 치지직 · SOOP<br/>시청자 수"]
    end

    Discord["Discord Webhook<br/>수집 결과 알림"]

    User -->|HTTPS| Nginx
    Nginx --> FE
    Nginx -->|/api| BE
    Certbot -.-> Nginx
    BE <--> Cache
    BE <--> DB

    CD -->|SSH| EC2
    Pipe --> EXT
    Pipe -->|upsert| DB
    Pipe --> Discord
```

- EC2 한 대에 Docker Compose로 컨테이너 4개(nginx, certbot, frontend, backend)를 올렸습니다. DB는 MongoDB Atlas를 썼습니다.
- 외부에는 Nginx의 80·443 포트만 열고, 프론트엔드와 백엔드는 컨테이너 내부 네트워크에서만 통신합니다.
- HTTPS 인증서는 Let's Encrypt로 발급받고, certbot 컨테이너가 12시간마다 갱신 여부를 확인합니다.
- 메모리가 작은 서버라 백엔드 힙을 512MB로 제한하고, 데이터 수집 스크립트는 별도 프로세스로 실행했습니다.

## 배포

`main`에 코드를 올리면 GitHub Actions가 서버에 SSH로 접속해 배포했습니다. 운영을 마친 뒤에는 수동 실행으로 바꿔 두었습니다.

1. 서버의 코드를 `origin/main`과 똑같이 맞춤 (`git fetch`, `git reset --hard`)
2. `docker compose build`로 이미지 빌드
3. `docker compose up -d`로 새 컨테이너로 교체
4. 쓰지 않는 이미지 정리

관련 파일: [`deploy.yml`](.github/workflows/deploy.yml) · [`deploy.sh`](deploy.sh) · [`docker-compose.yml`](docker-compose.yml)

## 보안과 상태 확인

| 항목 | 적용한 내용 |
|---|---|
| 접속 정보 | `.env`는 Git에서 제외, 서버 접속 정보는 GitHub Secrets에 보관 |
| 설정 누락 | 필수 환경 변수가 없으면 백엔드가 시작되지 않음 |
| 요청 제한 | IP 기준. 로그인·회원가입은 15분에 20회, API 전체는 15분에 1,000회 |
| 세션 쿠키 | HttpOnly, 운영 환경에서 Secure |
| 상태 확인 | `/health`를 30초마다 확인, 프로세스가 종료되면 컨테이너 자동 재시작 |

## 문제 해결

### 1. 사이트 전체가 502 오류 (2026.04)

- 확인: `docker ps -a`에서 백엔드 컨테이너가 재시작을 반복하고 있었고, `docker logs`에 구문 오류가 있었습니다. 코드를 합칠 때 남은 Git 충돌 표시가 원인이었습니다.
- 첫 번째 조치: 충돌 표시를 지우자 백엔드는 켜졌지만 502는 그대로였습니다.
- 두 번째 조치: Nginx 로그에서 프론트엔드 연결이 거부된 것(`Connection refused`)을 확인했습니다. 프론트엔드가 컨테이너 안쪽 연결만 받고 있어 `HOST=0.0.0.0`으로 바꾸자 사이트가 열렸습니다.
- 같은 날 백엔드와 프론트엔드의 외부 포트를 닫고 Nginx만 공개했습니다.

### 2. 백엔드 재시작 반복 (2026.05)

- 확인: 로그에 `TypeError: MongoStore.create is not a function`이 남아 있었습니다. 세션 저장 라이브러리(`connect-mongo` 6)를 `require`로 불러올 때 `.default`를 거쳐야 했습니다.
- 조치: 두 형식을 모두 처리하도록 [`backend/index.js`](backend/index.js)를 고쳤습니다. 이후 서버에서 직접 고치지 않고 저장소를 거쳐 배포했습니다.

### 3. 메모리 부족으로 배포 실패 (2026.06)

- 확인: 서버에서 React를 빌드하는 순간 메모리가 부족해 배포가 멈췄습니다.
- 조치: 운영에 필요 없는 소스맵 생성을 끄고 빌드에 쓰는 메모리를 1,024MB로 제한해 다시 배포했습니다. 설정은 [`frontend/Dockerfile`](frontend/Dockerfile)에 있습니다.

추천 결과와 수집 데이터 쪽 문제는 [추천 알고리즘과 데이터 수집](docs/RECOMMENDATION.md#추천데이터-문제-해결)에 정리했습니다.

## 주요 기능

- 가격 비교: 판매처별 최저가와 역대 최저가, 찜한 게임 할인 알림
- 맞춤 추천: Steam 보유 게임과 플레이 시간, 직접 고른 태그를 반영하고 추천 이유를 함께 표시
- 트렌드: 스팀 동시접속자와 방송 플랫폼 시청자 수를 이용한 인기 순위
- PC 사양 확인: 내 CPU·GPU로 최소 사양을 만족하는지 비교
- 회원: 이메일 인증 가입, Google·Naver·Steam 로그인, 1:1 문의

## 팀 구성

| 이름 | 담당 |
|---|---|
| 김주한 (팀장) | 기획, 백엔드 API와 DB 설계, 추천 로직, 데이터 수집, Docker·EC2 배포와 운영 |
| 조영진 | 프론트엔드 화면 UI |
| 이재우 | 백엔드·알고리즘 관련 화면 |

로그인 화면, 고객지원 게시판, PC 사양 비교는 팀원이 만들었습니다. 배포할 때 서버 코드를 원격 저장소와 맞추는 단계도 팀원이 워크플로에 처음 넣었습니다.

## 다시 만든다면

- 이미지를 GitHub Actions에서 빌드해 저장소(ECR 등)에 올리고, 서버는 내려받기만 하게 바꾸기
- 배포 전에 자동 테스트 단계 넣기
- 응답 시간과 오류를 볼 수 있는 모니터링 붙이기
- 백업을 서버 밖(S3 등)에 저장하고 복구까지 시험하기

## 기술 스택

| 영역 | 기술 |
|---|---|
| 인프라 | AWS EC2(Ubuntu), Docker Compose, Nginx, Let's Encrypt, GitHub Actions |
| 백엔드 | Node.js 20, Express, Mongoose, Passport |
| 프론트엔드 | React 19, React Router, Recharts, styled-components |
| 데이터 | MongoDB Atlas, Steam·IsThereAnyDeal·Twitch·치지직·SOOP 연동 |

## 로컬 실행

Node.js 20과 MongoDB 연결 주소(Atlas 무료 요금제 가능)가 필요합니다. `docker-compose.yml`은 운영 서버용이라 Nginx 설정과 인증서가 따로 있어야 합니다.

```bash
# 백엔드 (http://localhost:8000, API 문서 /api-docs)
cd backend
cp .env.example .env      # MONGODB_URI, SESSION_SECRET, JWT_SECRET 입력
npm install
npm start

# 프론트엔드 (http://localhost:3000, 새 터미널)
cd frontend
npm install
npm start
```

<details>
<summary>환경 변수 목록</summary>

| 변수 | 필수 | 설명 |
|---|---|---|
| `MONGODB_URI` | O | MongoDB 연결 문자열 |
| `SESSION_SECRET` | O | 세션 서명 키 |
| `JWT_SECRET` | O | JWT 서명 키 |
| `FRONTEND_URL`, `BACKEND_URL` | | 로컬은 `.env.example` 값 그대로 사용 |
| `STEAM_API_KEY` | | Steam 로그인·보유 게임 연동 |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | | Google 로그인 |
| `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET` | | Naver 로그인 |
| `ITAD_API_KEY` | | 가격 수집 |
| `TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET` | | Twitch 시청자 수 |
| `SOOP_CLIENT_ID`, `SOOP_CLIENT_SECRET` | | SOOP 시청자 수 |
| `DISCORD_WEBHOOK_URL` | | 수집 결과 알림 |

</details>

## 폴더 구조

```
AuraProject/
├── .github/workflows/     # 배포(deploy.yml), 데이터 수집(collector.yml)
├── backend/               # Express API, DB 모델, 수집 스크립트
├── frontend/              # React 화면
├── docs/                  # API, DB, 추천·수집 문서
├── docker-compose.yml     # nginx, certbot, frontend, backend
└── deploy.sh              # 서버에서 실행하는 배포 스크립트
```
