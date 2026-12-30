# API Timeout과 Retry 조합 정리

## 핵심 요약

- 일시 장애를 흡수하면서 사용자 대기 시간을 제한한다.
- 모든 timeout을 재시도하면 이미 처리 중인 쓰기가 중복될 수 있다.
- overall deadline을 먼저 정하고 per-try timeout을 나눈다.

## 개념 설명

API Timeout과 Retry 조합은 한 번의 요청 시간 제한과 여러 번 시도할 전체 예산을 함께 설계하는 문제다.

전체 deadline 안에서 per-try timeout, 최대 시도 횟수, backoff, retryable 오류를 제한하고 쓰기 요청은 idempotency key를 요구한다.

## 예시

```text
overall deadline=2s
try timeout=500ms
max attempts=3
backoff=100ms jitter
retry 408/429/503 only when request is replay-safe
```

전체 deadline 없이 try timeout만 반복하면 사용자가 기다릴 수 없는 긴 재시도 꼬리가 생긴다.

## 면접 답변 예시

> Timeout과 retry는 개별 시도 한도보다 사용자가 기다릴 overall deadline을 먼저 정하고 그 안에서 attempt 수와 backoff를 배분해야 합니다. Status code만 보지 않고 request가 replay-safe한지, server가 이미 처리했을 가능성과 body를 다시 보낼 수 있는지를 함께 판단하겠습니다. 429·503의 `Retry-After`를 따르고 쓰기는 idempotency key와 상태 조회가 있을 때만 제한적으로 재시도합니다. Client와 gateway가 중첩 retry하지 않게 책임을 한 계층에 두고 attempt, 남은 deadline과 최종 원인을 trace에 기록합니다.

## 장점

- retry storm을 줄이고 upstream 보호 정책과 맞출 수 있다.

## 단점

- client와 server가 동시에 재시도하면 부하가 배로 는다.

## 주의사항 / 실무 팁

- 쓰기 API는 idempotency key와 상태 조회를 함께 제공한다.
