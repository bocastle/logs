# WebRTC Signaling 정리

## 핵심 요약

- WebSocket이나 HTTP 등 제품에 맞는 제어 채널을 선택할 수 있다.
- WebRTC가 signaling 전송 방식을 정의한다고 오해하면 상호운용 계약이 빠진다.
- 모든 메시지에 sessionId, sender, protocol version을 넣는다.

## 개념 설명

WebRTC signaling은 peer 연결 전에 애플리케이션 서버를 통해 SDP offer, answer, ICE candidate와 방 참여 정보를 교환하는 별도 프로토콜이다.

호출자는 local description으로 offer를 보내고 수신자는 remote description 적용 뒤 answer를 반환하며, 양쪽은 session 식별자와 순서를 붙인 ICE candidate를 이어서 교환한다.

## 예시

```ts
const offer = await pc.createOffer();
await pc.setLocalDescription(offer);
signaling.send({ type: "offer", sessionId, sdp: pc.localDescription });

signaling.on("answer", async ({ sessionId: id, sdp }) => {
  if (id === sessionId) await pc.setRemoteDescription(sdp);
});
```

offer를 local description으로 설정한 뒤 sessionId와 함께 보낸다. answer와 ICE candidate도 같은 세션에 속하는지 확인해 이전 통화 메시지를 배제한다.

## 면접 답변 예시

> offer와 answer 상태를 기록해 협상 실패를 재현하기 쉽다. 동시 offer 충돌을 처리하지 않으면 양쪽 협상이 멈출 수 있다. 방 참여 권한을 확인한 연결에만 SDP와 ICE candidate를 전달한다.

## 장점

- 방 권한과 peer identity를 연결 전에 서버에서 확인할 수 있다.

## 단점

- 오래된 세션의 answer를 적용하면 signaling state 오류가 생긴다.

## 주의사항 / 실무 팁

- perfect negotiation 패턴으로 offer 충돌 역할을 정한다.
