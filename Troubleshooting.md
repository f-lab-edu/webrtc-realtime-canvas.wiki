# Troubleshooting

프로젝트 개발 과정에서 발생한 WebRTC 관련 트러블슈팅 기록.

---

## 1. SFU 미디어 전송

### 1.1 화면 공유 중지 시 검은 화면

**증상**

화면 공유 중지 시 다른 참가자 화면이 검은색으로 변함. 재접속 전까지 복구 불가.

**원인**

- Producer 종료 시점과 Consumer 상태 동기화 불일치
- 로컬 화면 공유와 원격 화면 공유 구분 로직 부재
- 화면 공유 중지 시 모든 비디오 스트림에 영향

**해결**

- 화면 공유 시작/중지 콜백에 socketId 명시적 포함
- 내 화면 공유 vs 다른 사람 화면 공유 구분 가능해짐
- 화면 공유 모드에서도 기존 VideoGrid 레이아웃 유지

---

### 1.2 Producer 충돌

**증상**

화면 공유 시작 시 카메라 비디오 사라짐. 반대로 카메라 켜면 화면 공유 중단됨.

**원인**

- 비디오 Producer 생성 시 화면 공유와 카메라 스트림 미구분
- mediasoup에서 같은 종류의 Producer는 하나만 유지되는데 이를 미고려
- 서로 덮어쓰는 문제 발생

**해결**

- Producer 생성 시 appData에 screenShare 플래그 추가
- 스트림 타입 구분 가능해짐
- 카메라 비디오와 화면 공유 동시 전송 가능

---

### 1.3 Worker 풀 불균형

**증상**

서버에 16개 mediasoup Worker 생성됨. 실제 사용은 3개뿐, 나머지 13개 유휴 상태. 특정 Worker에 부하 집중으로 해당 방 품질 저하.

**원인**

- 방 생성 시 단순 라운드로빈 방식으로 Worker 할당
- 부하 분산 미흡
- Worker별 리소스 사용량 모니터링 부재로 불균형 감지 불가

**해결**

- Worker 할당 방식을 Least-Connection 기반으로 변경
- mediasoup의 worker.getResourceUsage() API 활용
- 실시간 Worker 부하 측정
- 가장 여유 있는 Worker에 새 Router 할당

---

## 2. ICE 연결

### 2.1 ICE 연결 실패 (Cloudflare Tunnel 환경)

**증상**

로컬 개발 환경에서는 정상 연결됨. Cloudflare Tunnel 통한 원격 테스트에서 ICE 연결 실패.

**원인**

1. Cloudflare Tunnel이 UDP 미지원 → WebRTC 미디어 전송 차단
2. mediasoup 설정에서 announcedIp 미설정 → 클라이언트가 서버 실제 IP 찾지 못함

**해결**

- mediasoup 설정에서 announcedIp를 환경 변수로 설정
- 배포 환경에 맞게 조정 가능해짐
- TCP fallback 활성화로 UDP 차단 환경 대응
- 단, TCP 사용 시 지연 증가하므로 프로덕션에서는 UDP 환경 권장

---

## 3. RTP 통계 처리

### 3.1 RTP Timestamp 변환 오류

**증상**

RoomTrafficLogger에서 계산한 Jitter 값이 비정상적으로 큼. 실제 수십 ms여야 할 값이 수천 ms로 표시됨.

**원인**

- RTP timestamp 단위를 밀리초로 변환 시 클럭 레이트 미고려
- 비디오: 90kHz clock, 오디오: 48kHz clock
- 이를 무시하고 단순 계산하여 값이 뻥튀기됨

**해결**

- 미디어 종류별 클럭 레이트 적용
- 비디오: 90000으로 나눔, 오디오: 48000으로 나눔
- 정확한 밀리초 단위 변환 완료

---

## 4. 부하 테스트 분석

> 상세 분석은 [[Load Test Report]] 참조

### 4.1 이중 병목 구조 발견

**증상**

- 10인 테스트: Jitter 2.1초
- 30인 테스트: Jitter 3.0초 (1.4배만 증가)
- 참가자 3배 증가했는데 Jitter는 1.4배만 증가한 이유?

**원인**

- 10인: 네트워크 병목 (434Mbps > 100Mbps 베이스라인), CPU 여유 (50%)
- 30인: 네트워크 병목 + CPU 병목 (99%), 하지만 Jitter 미미하게 증가
- 네트워크가 먼저 포화되면 CPU에 도달하는 패킷 자체가 제한됨
- CPU 병목의 영향이 가려지는 구조

**해결**

- 스펙업 시 네트워크 대역폭과 CPU 동시 고려 필요
- Active Speaker 모드로 Consumer 수 감소 권장
- Simulcast로 대역폭 절감 (구현 완료)

---

## 현재 구현된 최적화

| 항목 | 상태 | 설명 |
|------|------|------|
| RoomTrafficLogger | 구현 완료 | 실시간 RTP 통계 수집 도구 |
| Simulcast | 구현 완료 | 3단계 해상도 자동 조절 (100k/300k/900k bps) |
| SpeakerView UI | 구현 완료 | Active Speaker 표시용 레이아웃 컴포넌트 |
| Active Speaker 모드 | 미구현 | Consumer 수 감소를 위한 서버 최적화 (권장사항) |

---

## 참고 문서

- [[Load Test Report]] - 부하 테스트 상세 결과
- [[Load-Testing-Tools]] - 테스트 환경 구성 가이드
- [[Architecture]] - 시스템 아키텍처
