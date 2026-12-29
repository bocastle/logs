# Message Replay Idempotency 정리

## 핵심 요약

- 운영 replay와 broker redelivery를 같은 경로로 처리한다.
- 불안정한 id는 동일 event를 새 message로 보이게 한다.
- producer event id를 replay에서도 그대로 보존한다.

## 개념 설명

message replay idempotency는 같은 과거 message가 다시 전달돼도 consumer의 최종 업무 상태와 side effect가 한 번 처리한 결과와 같게 만드는 성질이다.

안정된 message_id를 dedup store의 unique key로 기록하고 업무 update와 원자적으로 commit하며 외부 API에는 같은 idempotency key를 전달한다.

## 예시

```text
message replay id=evt-441
INSERT dedup(message_id=evt-441) ON CONFLICT DO NOTHING
inserted=true -> apply; inserted=false -> skip
```

dedup retention이 replay 가능한 message 보관 기간보다 짧으면 오래된 message_id를 잊어 중복 side effect가 다시 발생한다.

## 면접 답변 예시

> Message replay idempotency는 broker redelivery나 운영 replay로 같은 event가 와도 최종 업무 결과와 side effect가 한 번 처리한 것과 같게 만드는 성질입니다. Producer가 만든 안정적인 event ID를 replay에서도 보존하고 dedup insert와 업무 update를 같은 local transaction에 넣겠습니다. 외부 payment·notification은 local commit과 원자적이지 않으므로 outbox를 사용하고 상대 API에도 같은 idempotency key를 전달합니다. Dedup retention은 최대 replay 기간보다 길게 두며 skipped·applied·failed 결과를 event ID로 감사하고 오래된 replay를 실제로 시험합니다.

## 장점

- 중복 message의 결제·알림 실행을 막는다.

## 단점

- dedup store 장애가 consumer throughput을 막는다.

## 주의사항 / 실무 팁

- dedup retention을 message replay 기간보다 길게 둔다.
