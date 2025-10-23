# WebRTC 실시간 협업 서비스

2-4명 소규모 팀을 위한 화상 회의 및 화이트보드 협업 서비스. 
회원가입 없이 방 링크 공유만으로 즉시 협업 시작.

## 기능

- 웹캠/음성 화상 통화
- 실시간 공유 화이트보드  
- 화면 공유

## 기술 개요

### WebRTC P2P 아키텍처

미디어 스트림은 브라우저 간 직접 전송. 연결 수립에는 시그널링 서버 필요.

**시그널링**: Socket.io로 연결 협상 (SDP/ICE 교환)

**NAT 통과**: STUN/TURN 서버 활용  

**미디어**: P2P 직접 전송 (SimplePeer)  

**화이트보드**: 서버 중계 (순서 보장 필요)

### P2P 장단점

**장점**
- 저지연: 서버를 거치지 않아 빠른 응답
- 서버 부하 감소: 미디어 처리를 클라이언트에 분산
- 운영 비용 절감: 대역폭 및 컴퓨팅 비용 최소화

**단점**
- 연결 수 증가: N명 참가 시 N(N-1)/2개의 연결 필요
- 클라이언트 부하: 각 참가자가 모든 스트림 처리
- NAT 통과 실패: 제한적인 네트워크 환경에서 연결 불가

### 주요 기술 스택

| 계층 | 기술 | 선택 이유 |
|------|------|-----------|
| 프론트엔드 | Next.js + shadcn/ui | 파일 라우팅, Vercel 배포, UI 개발 효율 |
| 상태 관리 | React Context + Hooks | 커스텀 로직 격리 |
| 백엔드 | Express + Socket.io | WebSocket 폴백, 재연결 로직 |
| WebRTC | SimplePeer | 복잡한 API 추상화 |
| 화이트보드 | Fabric.js | Canvas 래퍼, 이벤트 시스템 |

### 확장성: SFU 전환

**전환 필요 시점**
- 5명 이상 참가: P2P mesh에서 연결 수 급증 (5명=10개, 10명=45개)
- 모바일 환경: 제한된 CPU/대역폭으로 다중 스트림 처리 부담
- 불안정한 네트워크: 하나의 연결 실패가 전체에 영향

**SFU 동작 방식**
- 각 클라이언트는 서버에 1개 연결만 유지
- 서버가 스트림을 선택적으로 포워딩
- 클라이언트 부하 일정, 서버 부하는 증가

**아키텍처 전환**
- Transport Interface로 P2P↔SFU 교체 가능 설계
- 참가자 수 기반 자동 선택
- 기존 React 컴포넌트 및 UI 유지

## 시작하기

- 

## 문서

- 

## 참고 자료

- [SimplePeer](https://github.com/feross/simple-peer)
- [Fabric.js](http://fabricjs.com/docs/)
- [Socket.io](https://socket.io/docs/v4/)
- [MDN WebRTC](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API)