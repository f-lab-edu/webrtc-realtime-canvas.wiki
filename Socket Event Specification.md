# Socket.io 이벤트 명세

클라이언트-서버 간 실시간 통신 계약. 모든 이벤트는 JSON 형식.

**표기법**

- C→S: Client to Server
- S→C: Server to Client
- S→C*: Server to All Clients (broadcast, 송신자 제외)

---

## 1. 방 관리 (Room Management)

참가자 입장/퇴장 및 방 상태 동기화.

|이벤트|방향|설명|Request|Response|
|---|---|---|---|---|
|`room:create`|C→S|새 방 생성|`{ userName: string }`|`room:created`|
|`room:created`|S→C|방 생성 완료|-|`{ roomId: string, userId: string, userName: string }`|
|`room:join`|C→S|기존 방 입장|`{ roomId: string, userName: string }`|`room:joined`|
|`room:joined`|S→C|방 입장 완료|-|`{ roomId: string, userId: string, userName: string, participants: Array }`|
|`user:joined`|S→C*|새 참가자 알림|-|`{ userId: string, userName: string, isHost: boolean }`|
|`room:leave`|C→S|방 퇴장|`{ roomId: string }`|-|
|`user:left`|S→C*|참가자 퇴장 알림|-|`{ userId: string, userName: string }`|
|`room:error`|S→C|방 관련 에러|-|`{ code: string, message: string }`|

### participants(참가자) 구조

```json
{
  "userId": "string",
  "userName": "string",
  "isHost": "boolean",
  "mediaState": {
    "audio": "boolean",
    "video": "boolean"
  }
}
```

### 에러 코드

- `ROOM_NOT_FOUND`: 방이 존재하지 않음
- `ROOM_FULL`: 방 정원 초과 (4명)
- `INVALID_NAME`: 이름 형식 오류 (2-20자)
- `INVALID_ROOM_ID`: roomId 형식 오류 (6자)

---

## 2. WebRTC 시그널링 (Signaling)

P2P 연결 수립을 위한 메타데이터 중계. 서버는 단순 전달만 수행.

| 이벤트                    | 방향    | 설명               | Payload                                                                 |
| ---------------------- | ----- | ---------------- | ----------------------------------------------------------------------- |
| `signal:offer`         | C→S→C | Offer SDP 전달     | `{ to: string, from: string, signal: { type: "offer", sdp: string } }`  |
| `signal:answer`        | C→S→C | Answer SDP 전달    | `{ to: string, from: string, signal: { type: "answer", sdp: string } }` |
| `signal:ice-candidate` | C→S→C | ICE Candidate 전달 | `{ to: string, from: string, candidate: Object }`                       |

### ICE Candidate 구조

```json
{
  "candidate": "string",
  "sdpMLineIndex": "number",
  "sdpMid": "string"
}
```

### 시그널링 흐름

WebRTC P2P 연결 수립 과정. 
서버는 시그널링 데이터를 중계만 하며 미디어 스트림은 관여하지 않음.

**단계별 동작**

1. **Offer 생성 및 전달**: User A가 RTCPeerConnection[^1]을 생성하고 SDP Offer를 서버를 통해 User B에게 전송
2. **Answer 생성 및 응답**: User B가 Offer를 수신하고 SDP Answer를 생성하여 User A에게 반환
3. **ICE Candidate 교환**: 양측이 네트워크 경로 정보(ICE Candidate)를 수집하여 상대방에게 전송
4. **P2P 연결 수립**: ICE 협상 완료 후 클라이언트 간 직접 미디어 스트림 전송

**서버 역할 제한**: 시그널링 메시지는 서버를 거치지만, 연결 수립 후 미디어 데이터는 Peer 간 직접 전송 (서버 대역폭 절약)

```mermaid
sequenceDiagram
    participant A as User A
    participant S as Server
    participant B as User B
    
    A->>S: signal:offer
    S->>B: signal:offer
    
    B->>S: signal:answer
    S->>A: signal:answer
    
    A->>S: signal:ice-candidate
    S->>B: signal:ice-candidate
    
    B->>S: signal:ice-candidate
    S->>A: signal:ice-candidate
    
    Note over A,B: P2P Connection Established
```

---

## 3. 화이트보드 동기화 (Whiteboard)

실시간 그리기 이벤트. 클라이언트는 16ms throttle 적용.

| 이벤트                     | 방향     | 설명            | Payload                                                                                                     |
| ----------------------- | ------ | ------------- | ----------------------------------------------------------------------------------------------------------- |
| `whiteboard:draw:start` | C→S→C* | 그리기 시작        | `{ roomId: string, userId: string, x: number, y: number, color: string, width: number, timestamp: number }` |
| `whiteboard:draw:move`  | C→S→C* | 그리기 진행        | `{ roomId: string, userId: string, x: number, y: number, timestamp: number }`                               |
| `whiteboard:draw:end`   | C→S→C* | 그리기 종료        | `{ roomId: string, userId: string, timestamp: number }`                                                     |
| `whiteboard:clear`      | C→S→C* | 전체 지우기 (호스트만) | `{ roomId: string, userId: string }`                                                                        |
| `whiteboard:snapshot`   | C→S→C  | 현재 상태 전달      | `{ to: string, data: string }` (Fabric.js JSON)                                                             |
| `whiteboard:error`      | S→C    | 권한 에러         | `{ code: "NOT_HOST", message: string }`                                                                     |

### 필드 설명

| 필드          | 타입     | 설명                    | 조건               |
| ----------- | ------ | --------------------- | ---------------- |
| `x`, `y`    | number | 캔버스 좌표                | 0 이상             |
| `color`     | string | 선 색상                  | hex 형식 (#000000) |
| `width`     | number | 선 굵기                  | 1-10             |
| `timestamp` | number | 이벤트 발생 시각             | milliseconds     |
| `data`      | string | Fabric.js toJSON() 결과 | -                |

### 스냅샷 시나리오

#### 동작 방식

1. **새 사용자 입장**: `room:join` 요청
2. **서버 응답**: `room:joined` (참가자 목록 포함)
3. **기존 참가자 알림**: `user:joined` 브로드캐스트
4. **호스트가 스냅샷 준비**: 현재 캔버스를 `Fabric.js toJSON()`으로 직렬화
5. **스냅샷 전송**: `whiteboard:snapshot` 이벤트로 새 참가자에게만 전달
6. **새 참가자**: 받은 JSON 데이터로 캔버스 복원

```mermaid
sequenceDiagram
    participant N as New User
    participant S as Server
    participant H as Host
    
    N->>S: room:join
    S->>N: room:joined
    S->>H: user:joined
    
    Note over H: 스냅샷 준비
    H->>S: whiteboard:snapshot
    S->>N: whiteboard:snapshot
```

---

## 4. 미디어 제어 (Media Control)

음소거, 비디오 끄기 등 상태 변경. 실제 스트림 제어는 P2P에서 발생.

|이벤트|방향|설명|Payload|
|---|---|---|---|
|`media:toggle`|C→S→C*|미디어 상태 변경|`{ roomId: string, userId: string, type: "audio"\|"video", enabled: boolean }`|
|`media:screen-share`|C→S→C*|화면 공유 토글|`{ roomId: string, userId: string, enabled: boolean }`|

### 동작 방식

**media:toggle**

로컬 제어와 원격 알림이 분리된 비동기 프로세스.
미디어 트랙은 P2P로 직접 전송되므로 서버 개입 없이 즉시 차단 가능.

1. **로컬 즉시 제어**: 클라이언트가 `track.enabled = false` 실행 (WebRTC 트랙 전송 중단)
2. **서버 알림**: `media:toggle` 이벤트로 상태 변경 브로드캐스트
3. **원격 UI 업데이트**: 다른 참가자는 음소거/비디오 끄기 아이콘 표시 (스트림은 이미 중단됨)

**media:screen-share**

화면 공유는 비디오 트랙을 교체하는 방식으로 구현.
기존 P2P 연결 유지하며 트랙만 변경.

1. **화면 공유 시작** (`enabled: true`):
    - `navigator.mediaDevices.getDisplayMedia()` 호출
    - 획득한 화면 공유 트랙을 `RTCRtpSender.replaceTrack()`으로 교체
    - 웹캠 트랙은 메모리에 보관 (복원용)
2. **화면 공유 종료** (`enabled: false`):
    - 보관된 웹캠 트랙을 `replaceTrack()`으로 복원
    - 화면 공유 트랙 정리 (`track.stop()`)

```mermaid
sequenceDiagram
    participant A as User A
    participant S as Server
    participant B as User B
    
    Note over A: 로컬 오디오 off
    A->>A: track.enabled = false
    
    A->>S: media:toggle<br/>(audio: false)
    S->>B: media:toggle<br/>(audio: false)
    
    Note over B: UI 업데이트<br/>(음소거 아이콘)
```

---

## 연결 상태 관리

|이벤트|방향|설명|Payload|
|---|---|---|---|
|`ping`|C→S|연결 확인|`{}`|
|`pong`|S→C|응답|`{ timestamp: number }`|
|`disconnect`|자동|연결 끊김 (Socket.io 내장)|`{ reason: string }`|
|`reconnect`|자동|재연결 성공 (Socket.io 내장)|-|

### 클라이언트 재연결 전략

1. `disconnect` 이벤트 수신
2. Socket.io 자동 재연결 시도 (지수 백오프)
3. `reconnect` 이벤트 수신
4. `room:join` 재전송으로 방 재입장

---

## 에러 처리

### 공통 에러 응답 형식

```json
{
  "code": "string",
  "message": "string",
  "details": "any (optional)"
}
```

### 에러 코드 전체 목록

|코드|이벤트|의미|대응|
|---|---|---|---|
|`ROOM_NOT_FOUND`|`room:error`|방이 존재하지 않음|방 생성 유도|
|`ROOM_FULL`|`room:error`|방 정원 초과 (4명)|다른 방 안내|
|`INVALID_NAME`|`room:error`|이름 형식 오류|재입력 요청 (2-20자)|
|`INVALID_ROOM_ID`|`room:error`|roomId 형식 오류|재입력 요청 (6자)|
|`NOT_HOST`|`whiteboard:error`|호스트 권한 필요|권한 안내|
|`SERVER_ERROR`|`room:error`|서버 내부 오류|재시도 안내|

### 에러 처리 플로우

클라이언트의 요청에 대한 서버 검증 및 에러 응답 시나리오.

**처리 원칙**

- **즉시 응답**: 검증 실패 시 요청 처리 전 에러 반환
- **명확한 코드**: 각 에러 상황마다 고유한 `code` 값으로 클라이언트 분기 처리 지원
- **복구 가능성**: 대응 방법을 `message`에 포함하여 사용자 액션 유도

**시나리오별 동작**

1. **방 입장 성공**: 유효한 `roomId`로 요청 시 `room:joined` 응답
2. **방 없음**: 존재하지 않는 `roomId` 입력 시 `ROOM_NOT_FOUND` 에러 → 클라이언트는 방 생성 UI 표시
3. **방 가득참**: 4명 초과 입장 시 `ROOM_FULL` 에러 → 다른 방 추천 또는 대기열 안내
4. **권한 없음**: 호스트가 아닌 사용자의 `whiteboard:clear` 시도 시 `NOT_HOST` 에러 → 호스트 권한 안내

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    
    %% 정상 케이스
    C->>S: room:join<br/>(valid roomId)
    S->>C: room:joined
    
    %% 방 없음
    C->>S: room:join<br/>(invalid roomId)
    S->>C: room:error<br/>(ROOM_NOT_FOUND)
    
    %% 방 가득참
    C->>S: room:join<br/>(full room)
    S->>C: room:error<br/>(ROOM_FULL)
    
    %% 권한 없음
    C->>S: whiteboard:clear<br/>(not host)
    S->>C: whiteboard:error<br/>(NOT_HOST)
```

---

## 테스트 체크리스트

### 정상 흐름

- [ ] 방 생성 및 roomId 수신
- [ ] 방 입장 및 participants 목록 수신
- [ ] 다른 참가자의 입장 알림 수신
- [ ] WebRTC Offer/Answer 교환
- [ ] ICE Candidate 교환
- [ ] 화이트보드 그리기 동기화
- [ ] 미디어 상태 변경 알림
- [ ] 화면 공유 토글
- [ ] 방 퇴장 및 알림

### 에러 케이스

- [ ] 존재하지 않는 방 입장 시도
- [ ] 가득 찬 방 입장 시도
- [ ] 잘못된 이름 형식
- [ ] 호스트가 아닌 유저의 clear 시도
- [ ] 네트워크 단절 및 재연결

### 성능

- [ ] draw:move 이벤트가 16ms 단위로 제한되는지
- [ ] 4명 동시 그리기 시 지연 측정
- [ ] ping 응답 시간 측정

---

## 참고 자료

- [Socket.io Documentation](https://socket.io/docs/v4/)
- [Socket.io Emit Cheatsheet](https://socket.io/docs/v4/emit-cheatsheet/)

[^1]: https://developer.mozilla.org/ko/docs/Web/API/RTCPeerConnection/RTCPeerConnection