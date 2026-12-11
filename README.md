# AuraProject: 플레이 성향 기반 게임 추천 서비스

Steam 플레이 기록과 사용자가 고른 취향 태그로 게임을 추천하고, 방송 플랫폼 시청자 수로 트렌드를 보여주는 웹 서비스입니다.

- 대학교 졸업작품 · 3인 팀 · 팀장 김주한 (백엔드 · 인프라 · 데이터 수집)
- 발표 후 서버를 내리고 데이터 수집을 중단해, 지금은 서비스하지 않습니다 (기존 도메인 playforyou.net)
- 문서: [API 명세](docs/API.md) · [DB 명세](docs/DATABASE.md) · 로컬 실행 후 Swagger `http://localhost:8000/api-docs`

## 인프라 운영 요약

| 항목 | 내용 |
|---|---|
| 기간 | 개발 약 9개월 · AWS EC2 실서비스 운영 약 3개월 (발표 후 종료) |
| 구성 | EC2 1대 + Docker Compose 컨테이너 4개 (nginx · certbot · frontend · backend), DB는 MongoDB Atlas |
| 외부 진입점 | Nginx(80/443)만 포트 공개, 백엔드·프론트는 내부 네트워크에서만 접근 |
| 배포 자동화 | GitHub Actions → SSH → `git reset --hard origin/main` → `docker compose build / up -d` |
| 배포 기록 | 2026.04~06 GitHub Actions 배포 155회 (성공 129 · 실패 25 · 취소 1) |
| 작은 서버 대응 | 프론트 빌드 메모리 부족 해결(소스맵 생성 생략 + 힙 1024MB 상한), 백엔드 힙 512MB 제한, 수집 스크립트는 `child_process`로 서비스 프로세스와 분리 실행 |
| 보안 | `.env`는 Git 제외, 접속 정보는 GitHub Secrets, 필수 환경변수 없으면 서버 기동 중단, 로그인 IP당 15분 20회 제한, HttpOnly·Secure 세션 쿠키 |
| 재시작·상태 확인 | `restart: always`(프로세스가 죽으면 재시작), `/health` 30초 헬스체크(상태 표시용), 인증서 12시간마다 갱신 확인 |


---

## 팀 구성

| 이름 | 역할 | 담당 |
|---|---|---|
| 김주한 | 팀장 | 기획, 백엔드 API·DB 설계, 추천 로직, 외부 API 연동, 데이터 수집, Docker·EC2 배포와 운영 |
| 조영진 | 프론트엔드 | 화면 UI |
| 이재우 | 백엔드 · 알고리즘 | 알고리즘 관련 화면 |

팀원이 만든 로그인 화면과 고객지원 게시판은 백엔드 인증·DB에 연결해 통합했습니다. 배포 워크플로 수정(트러블슈팅 4번)처럼 운영 문제를 팀원과 함께 해결한 경우도 있습니다.

---

## 문제 정의

| 문제 | 기존 서비스의 한계 | AuraProject의 접근 |
|---|---|---|
| 게임이 너무 많아 고르기 어렵다 | 스토어는 판매량 순 노출 위주 | 플레이 기록 + 선택 태그 기반 개인화 |
| 한 장르만 계속 추천된다 | 많이 한 장르일수록 더 추천 (필터 버블) | 포화 태그 감쇠로 새로운 장르 발견 유도 |
| "요즘 뜨는 게임"을 알기 어렵다 | 국내 방송 플랫폼 트렌드 미반영 | Twitch + 치지직 + SOOP 시청자 수를 트렌드 점수에 반영 |
| 가격·할인 정보가 흩어져 있다 | 스토어별로 직접 확인 필요 | 여러 스토어 가격 비교 + 할인 알림 |

---

## 핵심 기능

- 개인 맞춤 추천: Steam 계정 연동 → 보유 게임·플레이타임 분석 → 취향 벡터 생성 → 미보유 게임을 종합 · 가성비 · 트렌드 · 숨겨진 명작 · 멀티플레이 5개 섹션으로 추천 (추천 이유 문구 포함)
- 플레이어 유형별 가중치: 캐주얼 / 입문 / 중수 / 하드코어 / 스트리머 5가지 유형에 따라 리뷰·태그·트렌드·플레이 이력 가중치를 다르게 적용
- 트렌드 랭킹: 스팀 동시접속자 + 방송 플랫폼 시청자 수 기반 인기·급상승 정렬
- 가격 비교 & 알림: 스토어별 최저가, 역대 최저가, 찜한 게임 할인 시 알림
- PC 사양 체크: 내 CPU/GPU로 게임 최소 사양 충족 여부 확인
- 회원 기능: 자체 회원가입(이메일 OTP 인증) + Google · Naver · Steam 소셜 로그인
- 고객지원: FAQ, 1:1 문의, 관리자 답변 페이지

---

## 시스템 아키텍처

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

### 설계 포인트
- 수집 경로: 수집 워크플로를 GitHub Actions에 두었고, 서버 안에도 node-cron으로 수집·백업 스크립트를 예약했습니다. 두 경로에 같은 수집이 겹쳐 있었던 점은 회고에 적었습니다
- 작은 인스턴스에 맞춘 튜닝: Node 힙 512MB 제한, 프론트엔드 멀티스테이지 빌드로 런타임 이미지에서 Node 제거, 외부 의존성 없는 인메모리 TTL 캐시
- 장애 대비: Docker healthcheck(`/health`), `restart: always`, Graceful shutdown(SIGTERM 시 진행 중 요청 처리 후 DB 연결 종료), 필수 환경변수 누락 시 기동 거부

---

## 기술 스택

| 영역 | 기술 |
|---|---|
| Frontend | React 19, React Router 7, Recharts, styled-components |
| Backend | Node.js 20, Express 4, Mongoose 8, Passport (Local · JWT · Google · Naver · Steam) |
| Database | MongoDB Atlas (세션 저장소 connect-mongo 포함) |
| Data Collection | Axios, Cheerio, Puppeteer, Steam / ITAD / Twitch / 치지직 / SOOP API |
| Infra | AWS EC2, Docker, Docker Compose, Nginx, Let's Encrypt (Certbot) |
| CI/CD · Pipeline | GitHub Actions (배포, 스케줄 기반 데이터 수집) |
| 보안 | Helmet, express-rate-limit, bcrypt, JWT, HttpOnly 세션 쿠키, DOMPurify |
| 모니터링·알림 | Discord Webhook, 파일 로거, DB health check 스크립트 |

---

## 추천 알고리즘

태그 기반 콘텐츠 기반 필터링에 트렌드와 품질 신호를 결합한 하이브리드 스코어링입니다.

```mermaid
flowchart LR
    A[선택한 취향 태그] --> V[유저 취향 벡터]
    B[Steam 보유 게임<br/>+ 플레이타임] --> V
    V --> S{후보 게임별 점수}
    G[게임 태그 벡터] --> S
    T[트렌드 점수] --> S
    R[스팀 리뷰 긍정률] --> S
    S --> W[플레이어 유형별 가중합]
    W --> D[장르 다양성 보정]
    D --> O[추천 결과 + 추천 이유]
```

1. 유저 취향 벡터 (`backend/utils/vector.js`)
- 직접 선택한 태그: 강한 신호로 높은 가중치
- Steam 플레이타임: `log10(플레이타임)`으로 반영해 수천 시간 플레이한 게임 하나가 벡터를 지배하지 않도록 완화
- 포화 태그 감쇠: 특정 태그가 전체 플레이의 30% / 50% 이상이면 가중치 상한 적용
  → 배틀그라운드를 2,000시간 한 유저에게 FPS만 추천되는 필터 버블 방지

2. 유사도: 유저 벡터와 게임 태그 벡터의 코사인 유사도 (태그를 과도하게 단 게임은 페널티)

3. 플레이어 유형별 가중치 (`backend/controllers/recommendController.js`)

| 유형 | 리뷰 | 태그 | 트렌드 | 플레이 이력 | 특징 |
|---|---|---|---|---|---|
| 캐주얼 | 0.45 | 0.35 | 0.10 | 0.10 | 고난이도 게임 감점 |
| 입문 | 0.35 | 0.40 | 0.15 | 0.10 | |
| 중수 | 0.25 | 0.35 | 0.20 | 0.20 | |
| 하드코어 | 0.15 | 0.35 | 0.15 | 0.35 | 고난이도 가점 |
| 스트리머 | 0.20 | 0.25 | 0.40 | 0.15 | 멀티플레이 가점 |

4. 다양성 보정: 유사 장르를 버킷으로 묶어 상위 결과에 한 버킷이 최대 3개까지만 오도록 재배치

5. 설명 가능성: "RPG, 오픈월드 장르 취향에 맞는 게임 · 50% 할인 중"처럼 추천 이유를 함께 표시

---

## 데이터 파이프라인

GitHub Actions 스케줄로 실행되며, 결과는 Discord로 알림을 받습니다.

| 작업 | 주기 (KST) | 내용 |
|---|---|---|
| 트렌드 수집 | 매일 19:00 | 스팀 동시접속자 + Twitch · 치지직 · SOOP 시청자 수 → `trend_score`, 시계열은 `TrendHistory`에 저장 |
| 신규 게임 · 가격 | 매일 03:00 | 인기·신작 게임 신규 등록 (일 최대 30개), 3일 이상 지난 가격 갱신, 메타데이터 보완 |
| 주간 전수 갱신 | 매주 월 02:00 | 전체 게임 스팀 리뷰 긍정률 재계산 |
| 수동 작업 | `workflow_dispatch` | 태그 재매핑, 난이도·메타데이터 재계산, 전체 실행 |

- 트렌드 점수: `Twitch 시청자 + (치지직 + SOOP 시청자) × 2 + 스팀 동접자 × 0.3`. 한국 사용자 대상이라 국내 방송 플랫폼에 2배 가중치
- 한계: 치지직·SOOP 수집은 일부만 성공했고, 값이 0이면 Twitch·동접자 수로 추정값을 채우는 임시 코드가 `trend_collector.js`에 남아 있습니다 (회고의 개선 항목)
- 태그 정규화: Steam 원본 태그를 한국어 `smart_tags` 체계로 매핑 (`backend/utils/tagMapper.js`)
- 외부 API 실패 대응: 플랫폼별 연속 실패 카운트, 요청 간 딜레이, 실패해도 다음 단계는 계속 진행

---

## 배포 및 운영

```mermaid
sequenceDiagram
    participant Dev as 개발자
    participant GH as GitHub
    participant GA as GitHub Actions
    participant EC2 as AWS EC2

    Dev->>GH: git push (main)
    GH->>GA: deploy.yml 트리거
    GA->>EC2: SSH 접속
    EC2->>EC2: git reset --hard origin/main
    EC2->>EC2: docker compose build
    EC2->>EC2: docker compose up -d
    EC2->>EC2: docker image prune
```

| 항목 | 구현 |
|---|---|
| 배포 | 운영 당시 `main` 푸시 시 자동 배포 (`deploy.yml` → `deploy.sh`). 운영 종료 후 수동 실행으로 전환 |
| 헬스체크 | `GET /health`가 DB 연결 상태까지 반환 |
| 백업 | 서버 크론으로 매일 백업 스크립트 실행 (`backend/scripts/backup_db.js`). 저장 위치가 컨테이너 안이라 복구 시험은 하지 못함 |
| 트래픽 보호 | Rate Limit 4단계 (IP 기준): `/api` 전체 15분 1,000회, 일반 API 1분 100회(인증 API 제외), 추천 1분 100회, 로그인·회원가입 15분 20회 |

---

## 트러블슈팅

1~4번 날짜는 커밋과 GitHub Actions 실행 기록 기준입니다.

### 1. 502 Bad Gateway: 원인이 두 군데 있었던 경우 (2026-04-19)
- 현상: 사이트 전체가 502
- 진단: `docker ps -a`로 백엔드 컨테이너가 재시작을 반복하는 것을 확인 → `docker logs`에서 병합 때 남은 Git 충돌 마커로 인한 구문 오류 발견 → 고친 뒤에도 502 → Nginx 로그의 `Connection refused`로 프론트엔드 개발 서버가 컨테이너 외부 연결을 받지 않는 것을 확인
- 해결: 충돌 마커 제거, 프론트엔드에 `HOST=0.0.0.0` 지정. 같은 날 백엔드(8000)·프론트엔드(3000) 외부 포트를 닫고 Nginx(80/443)만 공개
- 배운 점: 502는 Nginx 뒤 어느 구간이든 원인이 될 수 있어, 컨테이너 상태 → 앱 로그 → 프록시 로그 순으로 좁혀야 함

### 2. 백엔드가 재시작을 반복하며 502 (2026-05-25)
- 현상: 백엔드 컨테이너가 `Restarting` 상태, 로그에 `TypeError: MongoStore.create is not a function`
- 원인: `connect-mongo` 6 버전을 `require`로 불러올 때 `.default`를 거쳐야 했음
- 해결: `require('connect-mongo').default ?? require('connect-mongo')`로 두 형식을 모두 처리 (`backend/index.js`)
- 배운 점: 처음에 서버에서 직접 고쳤더니 로컬 코드와 어긋나 같은 오류가 로컬에서 다시 났음. 이후 수정은 반드시 저장소를 거쳐 배포

### 3. 서버에서 프론트엔드 빌드 중 메모리 부족으로 배포 실패 (2026-06-08~09)
- 현상: EC2에서 직접 이미지를 빌드하는 구조라, React 빌드(webpack 번들링·소스맵 생성) 순간에 메모리가 부족해 배포가 실패
- 해결: 운영에 필요 없는 소스맵 생성을 끄고(`GENERATE_SOURCEMAP=false`) Node 힙 상한을 명시(`--max_old_space_size=1024`). 빌드 결과만 Nginx 이미지로 옮기는 멀티스테이지 빌드. 실패 16분 뒤 수정 배포 성공
- 더 나은 방향: CI에서 이미지를 빌드해 레지스트리에 올리고, 서버는 내려받기만 하도록 분리

### 4. 강제 푸시 뒤 서버의 `git pull`이 실패해 배포가 멈춤 (2026-05-04)
- 현상: 원격 main에 팀원 커밋이 있는 상태에서 강제 푸시(`--force`)를 한 뒤, 배포가 두 번 연속 실패
- 원인: 원격 main의 이력이 바뀌어 서버에 있던 main과 갈라졌고, 서버의 `git pull`(fetch + merge)이 병합에 실패
- 해결: 팀원이 워크플로에 `git fetch` + `git reset --hard origin/main`을 넣어 서버를 원격 기준으로 맞췄고, 이후 같은 단계를 `deploy.sh`에도 넣음. 강제 푸시 대신 브랜치와 PR로 올리는 방식으로 전환
- 주의: 서버를 원격에 강제로 맞추므로, 서버에서 직접 코드를 고치지 않는 것을 원칙으로 둠

### 5. 작은 EC2에서 수집 작업과 서비스가 메모리를 두고 경쟁
- 현상: Puppeteer(헤드리스 브라우저) 기반 수집이 API 서버와 같은 소형 EC2에서 돌면서, 메모리를 두고 서비스와 경쟁함
- 해결: 수집 스크립트를 `child_process`로 별도 프로세스에서 실행하고 Node 힙 상한을 설정. 수집 워크플로는 GitHub Actions에도 두었음

### 6. 태그를 여러 개 선택할수록 결과가 사라지는 문제
- 현상: 태그를 AND 조건으로 검색해 3~4개만 선택해도 결과가 0개가 됨
- 해결: 메인 목록은 OR(`$in`)로 후보를 넓힌 뒤, 일치 태그 수(`matchCount`)로 정렬해 "많이 맞는 게임이 위로" 오도록 변경

### 7. 외부 데이터 이상치 (비정상 가격, 잘못 매칭된 게임)
- 현상: 수십만 원짜리 가격, 게임이 아닌 앱이 섞여 들어옴
- 해결: 정상 가격 범위 필터, 성인·비게임 콘텐츠 정리, DB health check 스크립트로 수집 전후 데이터 품질 측정

### 8. 한 장르만 반복 추천되는 필터 버블
- 해결: 포화 태그 가중치 상한 + 장르 버킷 다양성 보정 (위 알고리즘 참고)

---

## 회고 및 개선 계획

기능을 붙이는 데 집중하느라 테스트 자동화와 모니터링은 뒤로 미뤘습니다. 지금 다시 보면 고칠 점은 다음과 같습니다.

| 현재 | 개선 방향 |
|---|---|
| 추천 API가 요청 본문의 `userId`를 신뢰 | 세션의 사용자 ID만 사용하도록 변경 (타인 ID로 추천 결과 조회 차단) |
| 일회성 데이터 보정·디버그 스크립트 다수 (`backend/scripts/`, `backend/scripts/dev/`) | 검증 로직을 수집 단계로 흡수, 스키마 검증 도입 |
| 수동 확인 위주의 테스트 | Jest + Supertest로 추천 API 단위·통합 테스트, CI에서 자동 실행 |
| 배포 전 테스트 단계 없음 | `test → build → deploy` 단계 분리, 이미지 레지스트리(ECR) 기반 배포 |
| 단일 인스턴스 인메모리 캐시 | Redis 도입으로 재시작 시 캐시 유지, 수평 확장 대비 |
| Discord 알림 위주의 모니터링 | Prometheus + Grafana로 응답시간·에러율·수집 성공률 대시보드 |
| 헬스체크가 unhealthy여도 컨테이너가 재시작되지 않음 | 상태 기반 재시작(오케스트레이터 또는 감시 스크립트) |
| 인증서 갱신 후 Nginx reload 자동화 없음 | 갱신 훅에서 `nginx -s reload` 실행 |
| 같은 수집이 Actions와 서버 크론 양쪽에 등록됨, 서버 크론은 시간대 미지정 | 수집 경로를 한쪽으로 정리하고 `TZ=Asia/Seoul` 명시 |
| 백업이 컨테이너 안에만 저장되고 복구 시험 없음 | 백업을 볼륨이나 외부 저장소(S3)로 옮기고 복구 절차 시험 |
| 치지직·SOOP 값이 없을 때 추정값으로 채움 | 추정값 제거, 수집 실패를 그대로 기록하고 점수 계산에서 제외 |
| 태그 기반 콘텐츠 필터링 | 찜·투표 데이터가 쌓이면 협업 필터링을 섞은 하이브리드 추천 |

---

## 로컬 실행 방법

### 사전 준비
- Docker, Docker Compose
- MongoDB 연결 URI (Atlas 무료 티어 가능)

### 1. 환경 변수 설정
```bash
cp backend/.env.example backend/.env
# MONGODB_URI, SESSION_SECRET, JWT_SECRET 은 필수
```

<details>
<summary>환경 변수 목록</summary>

| 변수 | 필수 | 설명 |
|---|---|---|
| `MONGODB_URI` | O | MongoDB 연결 문자열 |
| `SESSION_SECRET` | O | 세션 서명 키 |
| `JWT_SECRET` | O | JWT 서명 키 |
| `FRONTEND_URL`, `BACKEND_URL` | | 기본값 운영 도메인 |
| `STEAM_API_KEY` | | Steam 로그인·보유 게임 연동 |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | | Google 로그인 |
| `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET` | | Naver 로그인 |
| `ITAD_API_KEY` | | 가격 수집 |
| `TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET` | | Twitch 시청자 수 |
| `SOOP_CLIENT_ID`, `SOOP_CLIENT_SECRET` | | SOOP 시청자 수 |
| `DISCORD_WEBHOOK_URL` | | 수집 결과 알림 |

</details>

### 2. 실행
```bash
docker compose up -d --build
```

### 3. 데이터 수집 (최초 1회)
```bash
docker exec -d my-backend sh scripts/run_all.sh
docker exec my-backend tail -f /tmp/run_all.log
```

---

## 프로젝트 구조

```
AuraProject/
├── .github/workflows/
│   ├── deploy.yml          # main push → EC2 자동 배포
│   └── collector.yml       # 스케줄 기반 데이터 수집 파이프라인
├── backend/
│   ├── controllers/        # 추천 · 인증 · 투표
│   ├── routes/             # REST API 라우팅
│   ├── models/             # Game, User, TrendHistory, PriceHistory 등
│   ├── middleware/         # JWT 인증, 에러 핸들러
│   ├── utils/              # 벡터 연산, 태그 매핑, 캐시, 로거
│   ├── scripts/            # 데이터 수집 · 보정 · 백업
│   └── config/swagger.js   # API 문서
├── frontend/
│   └── src/                # 페이지, 컴포넌트, PC 사양 비교 데이터
├── docs/
│   ├── API.md              # API 명세
│   └── DATABASE.md         # DB(컬렉션) 명세
├── docker-compose.yml      # nginx · certbot · frontend · backend
└── deploy.sh
```
