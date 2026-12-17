# Distributed Transaction 보상 로그 정리

## 핵심 요약

- 부분 실패 위치와 보상 진행을 복구한다.
- 보상 자체가 실패해 장기 pending이 될 수 있다.
- 각 보상에 고유 idempotency key를 둔다.

## 개념 설명

compensation log는 saga 각 단계의 완료와 역연산 상태를 durable하게 기록해 부분 실패를 추적하고 보상을 재개하는 원장이다.

step별 idempotency key, forward result, compensation command와 status를 저장하고 역순으로 idempotent compensation을 실행한다.

## 예시

```text
saga=pay-91 step=reserve_inventory status=done
step=authorize_payment status=failed
compensation log: release_inventory key=pay-91:release status=pending -> done
```

보상은 시간을 되돌리는 rollback이 아니라 새 업무 action이므로 이미 배송된 상품이나 변동된 환율처럼 완전 복원이 불가능한 결과를 표현해야 한다.

## 면접 답변 예시

> Compensation log는 saga의 forward step과 보상 상태를 durable하게 남겨 worker가 재시작돼도 부분 실패를 이어 처리하는 원장입니다. Forward 결과와 log 기록 사이가 끊기지 않도록 local transaction과 outbox를 사용하고 각 step·compensation에 고유 idempotency key를 두겠습니다. 보상은 과거를 지우는 rollback이 아니라 환불이나 재고 해제라는 새 업무 action이라 이미 배송된 상품처럼 완전히 되돌릴 수 없는 상태도 표현해야 합니다. Pending age, retry 횟수와 last error에 경보를 두고 자동 한도를 넘으면 owner와 승인 절차가 있는 manual queue로 전환합니다.

## 장점

- worker 재시작 뒤 pending compensation을 이어 간다.

## 단점

- 비멱등 보상은 재시도 때 두 번 환불한다.

## 주의사항 / 실무 팁

- forward 완료와 log append를 outbox로 연결한다.
