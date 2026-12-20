# WebSocket Reconnect Backoff 정리

## 핵심 요약

- 장애 중 서버로 몰리는 재연결 요청을 완화할 수 있다.
- 성공 직후 attempt를 초기화하면 반복적으로 열렸다 닫히는 연결이 빠르게 재시도한다.
- 연결이 안정 시간 이상 유지된 뒤 attempt를 초기화한다.

## 개념 설명

WebSocket reconnect backoff는 연결 실패가 이어질수록 다음 attempt까지의 간격을 늘리고 jitter를 섞어 많은 클라이언트가 동시에 서버를 두드리는 일을 줄이는 재시도 정책이다.

기본 지연에 2의 attempt 제곱을 곱하되 최대값으로 제한하고 무작위 jitter를 더하며, 일정 시간 안정적으로 연결되었을 때만 attempt를 0으로 초기화한다.

## 예시

```ts
function reconnectDelay(attempt: number) {
  const exponentialBackoff = Math.min(30_000, 500 * 2 ** attempt);
  const jitter = Math.random() * exponentialBackoff * 0.3;
  return exponentialBackoff + jitter;
}
setTimeout(connect, reconnectDelay(attempt++));
```

exponential backoff를 30초로 제한하고 최대 30% jitter를 더한다. 서버가 명시한 재시도 가능 여부와 온라인 복귀 이벤트도 함께 반영해야 한다.

## 면접 답변 예시

> attempt와 지연을 기록해 연결 품질을 수치화할 수 있다. 인증 실패까지 자동 재시도하면 해결할 수 없는 요청을 반복한다. 브라우저 online 이벤트에서는 예약 timer를 정리하고 한 번만 즉시 시도한다.

## 장점

- 짧은 일시 오류는 빠르게 복구하고 장기 오류는 호출 빈도를 낮춘다.

## 단점

- 최대 지연이 없으면 사용자가 복구 후에도 지나치게 오래 기다린다.

## 주의사항 / 실무 팁

- 정책 위반과 인증 close code는 자동 재연결 대상에서 제외한다.
