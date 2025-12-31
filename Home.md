# WebRTC 실시간 협업 서비스

다중 사용자가 실시간으로 화상 채팅하며 협업 화이트보드를 사용하는 웹 애플리케이션.
SFU(Selective Forwarding Unit) 아키텍처 기반으로 **최대 100명**까지 지원.

## 프로젝트 목표

- 여러 프로토콜과 기술 스택이 협업하는 실시간 통신 시스템 구축
- WebRTC SFU, WebSocket, Canvas API를 통합하여 동작하는 전체 시스템 설계 및 구현
- 확장 가능한 미디어 서버 아키텍처 학습

## 기능

- 웹캠/음성 화상 통화 (최대 100명)
- 실시간 공유 화이트보드
- 화면 공유

---

## 기술 스택

| 영역 | 기술 | 설명 |
|------|------|------|
| Frontend | Next.js 16 + React 19 | App Router 기반 |
| UI | shadcn/ui | Tailwind CSS 컴포넌트 |
| Backend | Express + Socket.io | 시그널링 서버 |
| 미디어 | Mediasoup v3 (SFU) | 미디어 라우팅 서버 |
| Canvas | Fabric.js v6 | 화이트보드 렌더링 |
| 품질 | Biome, Jest | 린트, 테스트 |

---

## 시스템 아키텍처

### SFU (Selective Forwarding Unit) 구조

```mermaid
graph TB
    subgraph Clients["클라이언트들"]
        C1["Client A<br/>Producer + Consumer"]
        C2["Client B<br/>Producer + Consumer"]
        C3["Client C<br/>Producer + Consumer"]
    end

    subgraph SFU["Mediasoup SFU 서버"]
        Router["Router<br/>(미디어 라우팅)"]
        subgraph Workers["Worker Pool"]
            W1["Worker 1"]
            W2["Worker 2"]
        end
    end

    C1 -->|"Send Transport<br/>(Produce)"| Router
    C2 -->|"Send Transport<br/>(Produce)"| Router
    C3 -->|"Send Transport<br/>(Produce)"| Router

    Router -->|"Recv Transport<br/>(Consume)"| C1
    Router -->|"Recv Transport<br/>(Consume)"| C2
    Router -->|"Recv Transport<br/>(Consume)"| C3

    Router --- W1
    Router --- W2
```

**SFU 방식의 장점**:
- 클라이언트는 서버에 1개 연결만 유지 (P2P 대비 부하 감소)
- 서버가 미디어를 중계만 하고 인코딩/디코딩 없음 (MCU 대비 서버 부하 감소)
- 참가자 수 확장에 유리 (최대 100명 지원)

### Mediasoup 리소스 계층

```mermaid
graph TD
    Worker["Worker<br/>(C++ 프로세스)"]
    Router["Router<br/>(Room 단위)"]
    Transport["WebRTC Transport<br/>(참가자 단위)"]
    Producer["Producer<br/>(미디어 송신)"]
    Consumer["Consumer<br/>(미디어 수신)"]

    Worker --> Router
    Router --> Transport
    Transport --> Producer
    Transport --> Consumer
```

| 리소스 | 설명 | 단위 |
|--------|------|------|
| Worker | C++ 미디어 처리 프로세스 | CPU 코어 수 |
| Router | 미디어 라우팅 컨테이너 | Room 1개당 1개 |
| Transport | WebRTC 연결 | 참가자당 Send/Recv 2개 |
| Producer | 미디어 송신 핸들 | 트랙당 1개 (audio/video) |
| Consumer | 미디어 수신 핸들 | 원격 Producer당 1개 |

---

## 클라이언트 아키텍처

### Context-Service 패턴

```
Context (상태)              Service (로직)
─────────────              ─────────────
RoomContext     ←──────→   SocketService
MediaContext    ←──────→   SFUService
SFUContext      ←──────→   (mediasoup-client)
ChatContext     ←──────→   ChatService
WhiteboardContext ←─────→  WhiteboardService
```

**규칙**: Service는 Context에서만 인스턴스화

### 디렉토리 구조

```
app/                    # Next.js App Router
components/             # UI 컴포넌트
  ├─ room/              # 방 관련 (VideoGrid, ControlBar 등)
  ├─ chat/              # 채팅 UI
  ├─ whiteboard/        # 화이트보드 UI
  └─ ui/                # shadcn/ui 컴포넌트
contexts/               # React Context + 커스텀 훅
  └─ media/             # MediaContext 분할 (4개 훅)
services/               # 비즈니스 로직
  └─ sfu/               # SFUService 분할 (5개 Manager)
hooks/                  # 커스텀 훅
```

---

## 서버 아키텍처

### Manager-Handler 패턴

```
Handler (이벤트)           Manager (상태)
─────────────              ─────────────
roomHandler      ──────→   RoomManager
sfuHandler       ──────→   MediasoupManager
chatHandler      ──────→   (RoomManager 참조)
whiteboardHandler ─────→   (RoomManager 참조)
```

### 디렉토리 구조

```
server/
├─ index.js                 # 서버 진입점
├─ config/
│   └─ mediasoupConfig.js   # Mediasoup 설정
├─ handlers/                # Socket.io 이벤트 핸들러
│   ├─ roomHandler.js       # 방 입장/퇴장
│   ├─ sfuHandler.js        # SFU 시그널링 (15개 이벤트)
│   ├─ chatHandler.js       # 채팅
│   └─ whiteboardHandler.js # 화이트보드
└─ managers/
    ├─ RoomManager.js       # 방 상태 관리
    └─ mediasoup/           # Mediasoup 리소스 관리 (6개 Manager)
        ├─ WorkerPoolManager.js
        ├─ RouterManager.js
        ├─ TransportManager.js
        ├─ ProducerManager.js
        ├─ ConsumerManager.js
        └─ ResourceCleaner.js
```

---

## 데이터 흐름

### 1. 방 참가 및 SFU 초기화 시퀀스

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant M as Mediasoup

    C->>S: room:join
    S->>M: Router 생성 (없는 경우)
    S->>C: room:joined (rtpCapabilities)

    C->>C: Device.load(rtpCapabilities)
    C->>S: sfu:create-send-transport
    S->>M: createWebRtcTransport
    S->>C: transport 파라미터

    C->>S: sfu:create-recv-transport
    S->>M: createWebRtcTransport
    S->>C: transport 파라미터

    Note over C,M: Transport 준비 완료
```

### 2. 미디어 송신 플로우 (Produce)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant O as Other Clients

    C->>C: getUserMedia()
    C->>S: sfu:connect-transport (dtlsParameters)
    S->>C: connected

    C->>S: sfu:produce (kind, rtpParameters)
    S->>C: producerId
    S->>O: sfu:new-producer (producerId, socketId)
```

### 3. 미디어 수신 플로우 (Consume)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    S->>C: sfu:new-producer (producerId)
    C->>S: sfu:consume (producerId, rtpCapabilities)
    S->>C: consumer 파라미터 (id, kind, rtpParameters)

    C->>C: recvTransport.consume()
    C->>S: sfu:resume-consumer

    Note over C: 원격 비디오/오디오 재생
```

### 4. 통신 프로토콜 분리

| 프로토콜 | 용도 |
|----------|------|
| **WebSocket (Socket.io)** | 시그널링, 화이트보드, 채팅, 메타데이터 |
| **WebRTC (Mediasoup)** | 비디오/오디오/화면공유 스트림 |

**분리 이유**:
- 미디어: 지연 최소화 필요 → WebRTC (UDP 기반)
- 화이트보드: 순서 보장 필요 → WebSocket (서버 중계)

---

## 시작하기

### 필수 조건

- Node.js 18+
- Python 3 (mediasoup 빌드용)
- C++ 빌드 도구 (mediasoup 빌드용)

### 설치 및 실행

```bash
# 의존성 설치
npm install

# 프론트엔드 개발 서버 (포트 3000)
npm run dev

# 시그널링 서버 (포트 3001)
npm run server:dev
```

### 주요 명령어

```bash
npm run biome:check   # 린트 검사
npm run biome:fix     # 린트 자동 수정
npm test              # 테스트 실행
npm run load-test     # 부하 테스트
```

---

## 문서

- [Socket Event Specification](Socket-Event-Specification) - Socket.io 이벤트 명세
- [Architecture](Architecture) - 상세 아키텍처 설명
- [Load Test Report](Load-Test-Report) - 부하 테스트 결과
- [Load Testing Tools](Load-Testing-Tools) - 부하 테스트 도구 가이드
- [Troubleshooting](Troubleshooting) - 개발 과정 트러블슈팅 기록

### 보관 문서 (Archive)

- [WebRTC Basic](archive/WebRTC-Basic) - WebRTC 기초 개념
- [Differences by WebRTC Protocol Type](archive/Differences-by-WebRTC-Protocol-Type) - P2P/SFU/MCU 비교
- [Why does WebRTC use the UDP protocol](archive/Why-does-WebRTC-use-the-UDP-protocol) - UDP 프로토콜 선택 이유

## 참고 자료

- [Mediasoup](https://mediasoup.org/documentation/v3/)
- [mediasoup-client](https://mediasoup.org/documentation/v3/mediasoup-client/)
- [Fabric.js](http://fabricjs.com/docs/)
- [Socket.io](https://socket.io/docs/v4/)
- [MDN WebRTC](https://developer.mozilla.org/ko/docs/Web/API/WebRTC_API)
