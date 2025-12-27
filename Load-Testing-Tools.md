# Load Testing Tools

Puppeteer 기반 SFU 부하 테스트 도구 가이드.

---

## 1. 개요

이 도구는 Puppeteer를 사용하여 가상 클라이언트를 생성하고, SFU 서버의 동시 접속 한계를 측정합니다.

```mermaid
flowchart LR
    subgraph Host["호스트 머신"]
        Frontend["Next.js Frontend<br/>:3000"]
        LoadTest["부하 테스트<br/>(Puppeteer)"]
        SFU["SFU Server<br/>:3001"]
    end

    Frontend -->|WebRTC/Socket.io| SFU
    LoadTest -->|"가상 클라이언트 (Headless Chrome)"| Frontend
```

---

## 2. 구성 요소

| 구성 요소 | 파일 | 설명 |
|-----------|------|------|
| **CLI** | `tests/load-test/cli.js` | 명령줄 인터페이스 |
| **VirtualClient** | `tests/load-test/VirtualClient.js` | Puppeteer 기반 가상 클라이언트 |
| **LoadTestRunner** | `tests/load-test/LoadTestRunner.js` | 단일 방 부하 테스트 |
| **MultiRoomRunner** | `tests/load-test/MultiRoomRunner.js` | 다중 방 부하 테스트 |
| **GradualLoad** | `tests/load-test/scenarios/gradual-load.js` | 점진적 부하 시나리오 |

---

## 3. 빠른 시작

### 3.1 사전 준비

```bash
# 1. 시그널링 서버 시작
npm run server:dev

# 2. 프론트엔드 시작
npm run dev
```

### 3.2 기본 실행

```bash
# 기본 부하 테스트 (5명, 10초 간격, 3분)
npm run load-test

# 단일 클라이언트 테스트
npm run load-test:single
```

---

## 4. CLI 옵션

### 4.1 단일 방 테스트 (기본)

```bash
npm run load-test -- [옵션]
```

| 옵션 | 설명 | 기본값 |
|------|------|--------|
| `-r, --room <roomId>` | 테스트할 방 ID | `load-test-{timestamp}` |
| `-u, --users <count>` | 목표 사용자 수 | `5` |
| `-i, --interval <seconds>` | 사용자 추가 간격 | `10` |
| `-d, --duration <minutes>` | 테스트 지속 시간 | `3` |
| `-s, --server <url>` | 프론트엔드 URL | `http://localhost:3000` |
| `--no-headless` | 브라우저 창 표시 | `false` |
| `--stress` | 스트레스 테스트 모드 | `false` |
| `-o, --output <path>` | 결과 저장 경로 | `./metrics` |

### 4.2 다중 방 테스트

```bash
npm run load-test -- multi [옵션]
```

| 옵션 | 설명 | 기본값 |
|------|------|--------|
| `-n, --rooms <count>` | 생성할 방 개수 | `3` |
| `-u, --users <count>` | 전체 사용자 수 | `30` |
| `-v, --video <path>` | 비디오 파일 경로 | - |

### 4.3 단일 클라이언트 테스트

```bash
npm run load-test:single -- [옵션]
```

| 옵션 | 설명 | 기본값 |
|------|------|--------|
| `-r, --room <roomId>` | 방 ID | `test-room` |
| `-t, --timeout <seconds>` | 연결 유지 시간 | `30` |

---

## 5. 테스트 시나리오

### 5.1 점진적 부하 테스트

```bash
npm run load-test -- --room perf-test --users 10 --interval 10 --duration 5
```

- 10초마다 1명씩 추가
- 최대 10명까지 도달
- 5분 동안 유지 후 종료

### 5.2 스트레스 테스트

```bash
npm run load-test -- --room stress-test --users 10 --stress --duration 3
```

- 10명 동시 접속 시도
- 3분 동안 유지
- 순간 부하 처리 능력 확인

### 5.3 다중 방 테스트

```bash
npm run load-test -- multi --rooms 3 --users 30 --interval 5
```

- 3개 방 생성
- 30명을 완전 랜덤 분배
- 5초 간격으로 순차 투입

### 5.4 비디오 파일 트래픽 테스트

```bash
npm run load-test -- multi --rooms 3 --users 15 --video ./test-video.mp4
```

- mp4/webm 파일로 실제 비트레이트 트래픽 발생
- Canvas 패턴보다 높은 CPU 부하

### 5.5 디버깅

```bash
npm run load-test:single -- --room debug --no-headless --timeout 60
```

- 1명만 연결
- 브라우저 창 표시
- 연결 과정 시각적 확인

---

## 6. 결과 확인

### 6.1 클라이언트 측 메트릭

```bash
# 결과 파일 목록
ls ./metrics/

# JSON 결과 확인
cat ./metrics/load-test-*.json
```

**출력 예시**:
```json
{
  "testId": "load-test-2025-12-27T10-00-00-000Z",
  "roomId": "test-room",
  "totalUsers": 10,
  "duration": 180,
  "clients": [
    { "id": "user-1", "connected": true, "latency": 50 }
  ]
}
```

### 6.2 서버 측 메트릭 API

```bash
# 실시간 SFU 메트릭
curl http://localhost:3001/sfu/stats | jq .

# 헬스 체크
curl http://localhost:3001/health
```

### 6.3 로그 파일

```bash
# 트래픽 로그
cat ./logs/traffic/traffic-*.log

# CPU 프로파일 (Chrome DevTools에서 열기)
ls ./logs/profile/*.cpuprofile
```

---

## 7. 가상 클라이언트 동작

### 7.1 VirtualClient 동작 순서

1. Puppeteer로 Headless Chrome 시작
2. `http://localhost:3000/room/{roomId}` 접속
3. 가짜 미디어 스트림 주입 (Canvas 패턴 또는 비디오 파일)
4. 닉네임 입력 및 방 참가
5. 연결 상태 모니터링
6. 테스트 종료 시 브라우저 종료

### 7.2 가짜 미디어 스트림

```javascript
// Canvas 패턴 (기본)
const canvas = document.createElement('canvas');
const ctx = canvas.getContext('2d');
// ... 패턴 그리기
const stream = canvas.captureStream(30);

// 비디오 파일 (--video 옵션)
const video = document.createElement('video');
video.src = 'http://localhost:3000/video/test.mp4';
const stream = video.captureStream();
```

---

## 8. Docker 환경

### 8.1 Docker로 SFU 실행

```bash
# Docker 이미지 빌드
docker-compose build

# SFU 서버 시작 (리소스 제한 적용)
docker-compose up -d

# 로그 확인
docker-compose logs -f sfu-server

# 종료
docker-compose down
```

### 8.2 docker-compose.yml

```yaml
services:
  sfu-server:
    build: ./server
    ports:
      - "3001:3001"
      - "10000-10100:10000-10100/udp"
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
```

---

## 9. 트러블슈팅

### 9.1 연결 실패

| 문제 | 해결 방법 |
|------|-----------|
| ICE 연결 실패 | SFU 서버 실행 여부 확인 |
| 타임아웃 | 프론트엔드 실행 여부 확인 |
| 포트 충돌 | 기존 프로세스 종료 후 재시작 |

### 9.2 Puppeteer 오류

| 문제 | 해결 방법 |
|------|-----------|
| Chrome 실행 실패 | `npm install` 재실행 |
| 메모리 부족 | `--users` 수 줄이기 |
| 브라우저 크래시 | `--no-headless`로 디버깅 |

### 9.3 Windows 특이사항

```bash
# Docker 사용 시 ANNOUNCED_IP 설정
MEDIASOUP_ANNOUNCED_IP=host.docker.internal
```

---

## 10. 파일 구조

```
tests/
└── load-test/
    ├── cli.js                  # CLI 진입점
    ├── VirtualClient.js        # 가상 클라이언트
    ├── LoadTestRunner.js       # 단일 방 테스트
    ├── MultiRoomRunner.js      # 다중 방 테스트
    ├── utils/
    │   ├── fake-media.js       # 가짜 미디어 생성
    │   ├── logger.js           # 로깅 유틸
    │   └── userDistributor.js  # 사용자 방 분배
    └── scenarios/
        └── gradual-load.js     # 점진적 부하 시나리오

metrics/                        # 테스트 결과 (자동 생성)
├── load-test-*.json            # 클라이언트 측 메트릭
└── load-test-*.csv             # 시계열 메트릭

logs/                           # 서버 로그 (자동 생성)
├── traffic/                    # RoomTrafficLogger 출력
├── profile/                    # CpuProfiler 출력
└── join-failures/              # JoinFailureLogger 출력
```

---

## 11. 참고 자료

- [Puppeteer 공식 문서](https://pptr.dev/)
- [Mediasoup 부하 테스트 가이드](https://mediasoup.org/documentation/v3/performance/)
- [Loadero (원격 부하 테스트 SaaS)](https://loadero.com)
