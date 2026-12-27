# Web Push Subscription Lifecycle 정리

## 핵심 요약

- 브라우저가 endpoint를 교체해도 알림 전달을 복구할 수 있다.
- 오래된 endpoint와 새 endpoint를 함께 남기면 중복 알림이 갈 수 있다.
- endpoint를 unique key로 두고 같은 기기의 변경을 upsert한다.

## 개념 설명

Web Push Subscription Lifecycle은 브라우저의 PushSubscription 생성, 서버 등록, endpoint 교체, 권한 철회, 발송 실패 정리를 지속적으로 맞추는 관리 흐름이다.

앱 시작과 `pushsubscriptionchange`에서 현재 구독을 서버에 upsert하고, push 서비스가 404 또는 410을 반환하면 서버가 만료된 endpoint를 삭제해야 한다.

## 예시

```js
self.addEventListener("pushsubscriptionchange", (event) => {
  event.waitUntil((async () => {
    const next = await self.registration.pushManager.subscribe(SUBSCRIBE_OPTIONS);
    await fetch("/api/push/subscriptions", {
      method: "PUT",
      body: JSON.stringify(next),
    });
  })());
});
// 발송 서버는 410 응답을 받은 PushSubscription을 삭제한다.
```

pushsubscriptionchange에서 새 PushSubscription을 만들고 서버 값을 교체한다. 발송 시 410 Gone은 재시도 대상이 아니라 endpoint 정리 신호다.

## 면접 답변 예시

> 만료 endpoint를 정리해 발송 비용과 오류 지표를 낮출 수 있다. 사용자 로그아웃 때 구독 소유자를 정리하지 않으면 다음 계정에 잘못 연결될 수 있다. 로그아웃과 계정 삭제에서 서버 구독 연결 및 브라우저 unsubscribe를 처리한다.

## 장점

- 기기별 구독의 생성과 제거 상태를 서버에서 추적할 수 있다.

## 단점

- 410을 일반 일시 오류로 재시도하면 실패 queue가 계속 커진다.

## 주의사항 / 실무 팁

- 404와 410 발송 응답에서 구독을 즉시 비활성화한다.
