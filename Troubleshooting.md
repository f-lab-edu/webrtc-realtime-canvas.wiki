# Troubleshooting

프로젝트 개발 과정에서 발생한 WebRTC 관련 트러블슈팅 기록.

---

## 1. SFU 미디어 전송

### 1.1 화면 공유 중지 시 검은 화면

**Impact**

- 화면 공유 중지 시 다른 참가자 화면이 검은색으로 변함
- 재현율 100%, 재접속 전까지 복구 불가

**발견 방법**

- 화면 공유 기능 통합 테스트 중 발견
- 브라우저 개발자 도구에서 MediaStream 상태 확인
- Consumer의 track이 ended 상태로 전환되지 않고 있음을 확인

**Timeline**

1. 화면 공유 기능 구현 완료
2. 통합 테스트 중 검은 화면 발견
3. MediaStream 상태 디버깅
4. Producer/Consumer 동기화 문제 확인
5. socketId 기반 구분 로직 추가
6. 1일 내 수정 완료

**Root Cause**

1. 화면이 검은색으로 변함
2. → Consumer가 정리되지 않음
3. → 화면 공유 중지 이벤트가 잘못된 Consumer에 전달됨
4. → 로컬/원격 화면 공유를 구분하지 못함
5. → **근본 원인: Producer/Consumer 라이프사이클 설계 시 다중 스트림 미고려**

**해결**

- 화면 공유 시작/중지 콜백에 socketId 명시적 포함
- 내 화면 공유 vs 다른 사람 화면 공유 구분 가능해짐
- 화면 공유 모드에서도 기존 VideoGrid 레이아웃 유지

**결과**

| 지표 | Before | After |
|------|--------|-------|
| 재현율 | 100% | 0% |
| 재접속 필요 | 필수 | 불필요 |

**Lessons Learned**

- Producer/Consumer 라이프사이클은 반드시 동기화 필요
- 다중 스트림(카메라 + 화면 공유) 시나리오를 설계 단계에서 고려해야 함

---

### 1.2 Producer 충돌

**Impact**

- 화면 공유 시작 시 카메라 비디오 사라짐
- 카메라 + 화면 공유 동시 사용 불가

**발견 방법**

- 화면 공유 기능 통합 테스트 중 발견
- mediasoup-client 로그에서 기존 Producer 종료 확인
- 동일 kind의 Producer가 덮어쓰여지는 것을 확인

**Timeline**

1. 초기 MVP: 카메라 비디오만 지원
2. 화면 공유 기능 추가 요구사항
3. 기능 구현 후 테스트
4. 카메라와 화면 공유 충돌 발견
5. mediasoup Producer 동작 방식 분석
6. appData로 스트림 타입 구분 적용

**Root Cause**

1. 카메라 비디오가 사라짐
2. → 화면 공유 Producer가 카메라 Producer를 덮어씀
3. → 두 Producer를 구분하지 못함
4. → kind(video)만으로 Producer를 식별
5. → **근본 원인: 초기 설계 시 비디오 트랙 1개만 가정**

**해결**

- Producer 생성 시 appData에 screenShare 플래그 추가
- 스트림 타입 구분 가능해짐
- 카메라 비디오와 화면 공유 동시 전송 가능

**결과**

| 지표 | Before | After |
|------|--------|-------|
| 동시 전송 | 불가 | 가능 |
| Producer 수 | 1개 (충돌) | 2개 (공존) |

**Lessons Learned**

- 요구사항 확장 시 기존 데이터 구조와 식별 로직 검토 필수
- mediasoup appData는 스트림 메타데이터 관리에 유용

---

### 1.3 Worker 풀 불균형 (해결)

**Impact**

- 16개 Worker 중 3개만 사용 (18% 활용률)
- 특정 Worker에 부하 집중 → 해당 방 품질 저하 가능성

**발견 방법**

- 부하 테스트 중 `worker.getResourceUsage()` API로 확인
- Worker별 CPU 사용량 편차 발견

**Timeline**

1. 라운드로빈 방식으로 Worker 할당 구현
2. 부하 테스트 실행
3. Worker별 리소스 사용량 모니터링
4. 불균형 발견 (3개만 사용)
5. Least-Connection 알고리즘 설계 검토
6. **Least-Connection 알고리즘 구현 완료**

**Root Cause**

1. 특정 방의 품질이 저하될 수 있음
2. → 해당 방이 과부하된 Worker에 할당될 수 있음
3. → Worker 간 부하 분산이 안 됨
4. → 라운드로빈은 현재 부하를 고려하지 않음
5. → **근본 원인: 정적 할당 방식의 한계**

**해결**

- `WorkerPoolManager`에 Least-Connection 알고리즘 구현
- Worker별 Router 카운트 실시간 추적 (`workerRouterCounts` Map)
- 새 Router 생성 시 가장 적은 Router를 가진 Worker에 할당
- Router 생성/삭제 시 카운트 자동 증감
- Worker 장애 시 자동 재생성 (운영 환경)

```javascript
// WorkerPoolManager.js - 핵심 로직
getLeastLoadedWorker() {
  let leastLoadedWorker = this.workers[0];
  let minCount = this.workerRouterCounts.get(leastLoadedWorker.pid) || 0;

  for (const worker of this.workers) {
    const count = this.workerRouterCounts.get(worker.pid) || 0;
    if (count < minCount) {
      minCount = count;
      leastLoadedWorker = worker;
    }
  }
  return leastLoadedWorker;
}
```

**결과**

| 지표 | Before (라운드로빈) | After (Least-Connection) |
|------|---------------------|--------------------------|
| 할당 방식 | 순차 할당 (정적) | 부하 기반 할당 (동적) |
| Worker 활용률 | 18% (3/16) | 균등 분배 |
| 부하 추적 | 없음 | Router 카운트 실시간 추적 |

**Lessons Learned**

- 로드 밸런싱은 정적 할당보다 동적 부하 기반이 효과적
- mediasoup Worker는 `getResourceUsage()`로 실시간 모니터링 가능
- Router 카운트 기반 Least-Connection은 구현이 간단하면서도 효과적

---

## 2. ICE 연결

### 2.1 ICE 연결 실패 (Cloudflare Tunnel 환경)

**Impact**

- 원격 부하 테스트 시 연결 성공률 0%
- 로컬에서는 정상 동작하여 배포 전까지 발견 불가

**발견 방법**

- Loadero 클라우드 부하 테스트 실행
- `chrome://webrtc-internals`에서 ICE connection state 확인
- ICE candidate 교환은 성공하나 연결 수립 실패 확인

**Timeline**

1. 로컬 개발 환경에서 정상 동작 확인
2. 원격 테스트를 위해 Cloudflare Tunnel 도입
3. Loadero에서 부하 테스트 실행
4. ICE 연결 100% 실패
5. webrtc-internals로 ICE 상태 분석
6. announcedIp 설정 + TCP fallback 적용
7. 연결 성공

**Root Cause**

1. 원격 클라이언트가 연결 실패함
2. → ICE candidate 연결 수립 실패
3. → 클라이언트가 서버 IP를 찾지 못함
4. → announcedIp가 127.0.0.1로 설정됨
5. → **근본 원인: 로컬/원격 환경 차이를 테스트하지 않음**

**해결**

- mediasoup 설정에서 announcedIp를 환경 변수로 분리
- 로컬/스테이징/프로덕션 환경별 설정 가능해짐
- TCP fallback 활성화로 UDP 차단 환경 대응

**결과**

| 지표 | Before | After |
|------|--------|-------|
| 연결 성공률 | 0% | 100% |
| 환경 설정 | 하드코딩 | 환경 변수 분리 |

**Lessons Learned**

- 로컬에서 성공해도 원격/배포 환경 테스트 필수
- `chrome://webrtc-internals`는 ICE 디버깅에 필수 도구

---

## 3. 부하 테스트 분석

> 상세 분석은 [[Load Test Report]] 참조

### 3.1 이중 병목 구조 발견

**Impact**

- 10인 테스트: Jitter 2.1초 (서비스 불가 수준)
- 30인 테스트: Jitter 3.0초
- 참가자 3배 증가 대비 Jitter 1.4배만 증가 (비선형 관계)

**발견 방법**

- mediasoup `producer.getStats()` API 기반 커스텀 트래픽 로거 구현
- 1초 간격으로 Jitter, RTT, 패킷 손실률, 대역폭 수집
- Loadero 클라우드에서 10인/30인 부하 테스트 실행

**Timeline**

1. 10인 1080P 테스트 실행
2. Jitter 2.1초로 비정상적으로 높음
3. 30인 테스트 실행
4. Jitter 3.0초 (예상보다 적은 증가)
5. CPU/네트워크 병목 지점 분석
6. 이중 병목 구조 발견
7. 스펙업 가이드라인 도출

**Root Cause**

1. Jitter가 예상보다 적게 증가함
2. → 10인에서 이미 병목 발생
3. → 네트워크 대역폭 초과 (434Mbps > 100Mbps)
4. → 30인에서 CPU도 포화 (99%)
5. → **근본 원인: 네트워크 병목이 CPU 병목을 가리는 이중 병목 구조**

**해결**

- 스펙업 시 네트워크 대역폭과 CPU 동시 고려 필요
- Active Speaker 모드로 Consumer 수 감소 방법도 고려
- Simulcast로 대역폭 절감 (구현 완료)

**결과**

| 지표 | 10인 | 30인 | 분석 |
|------|------|------|------|
| Jitter | 2.1초 | 3.0초 | 1.4배 증가 |
| CPU | 50% | 99% | 포화 |
| 네트워크 | 434Mbps | 1,272Mbps | 베이스라인 초과 |
| 병목 지점 | 네트워크 | 네트워크 + CPU | 이중 병목 |

**Lessons Learned**

- 성능 이슈는 단일 원인이 아닐 수 있음, 다중 병목 고려 필요
- 네트워크 병목이 먼저 발생하면 CPU 병목 영향이 가려짐

---

## 현재 구현된 최적화

| 항목 | 상태 | 설명 |
|------|------|------|
| Least-Connection | 구현 완료 | Worker별 Router 카운트 기반 동적 부하 분산 |
| 트래픽 로거 | 구현 완료 | mediasoup getStats() API 기반 실시간 RTP 통계 수집 |
| Simulcast | 구현 완료 | 3단계 해상도 자동 조절 (100k/300k/900k bps) |
| SpeakerView UI | 구현 완료 | Active Speaker 표시용 레이아웃 컴포넌트 |
| Active Speaker 모드 | 미구현 | Consumer 수 감소를 위한 서버 최적화 (권장사항) |

---

## 사용된 디버깅 도구

| 도구 | 용도 |
|------|------|
| `chrome://webrtc-internals` | ICE 상태, RTP 통계, 연결 상태 확인 |
| `worker.getResourceUsage()` | mediasoup Worker CPU/메모리 사용량 |
| `producer/consumer.getStats()` | RTP 통계 (Jitter, RTT, 패킷 손실) |
| 커스텀 트래픽 로거 | getStats() 기반 1초 간격 메트릭 수집 및 세션별 집계 |
| 브라우저 개발자 도구 | MediaStream 상태 확인 |

---

## 참고 문서

- [[Load Test Report]] - 부하 테스트 상세 결과
- [[Load-Testing-Tools]] - 테스트 환경 구성 가이드
- [[Architecture]] - 시스템 아키텍처
