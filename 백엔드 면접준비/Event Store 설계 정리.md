# Event Store 설계 정리

## 핵심 요약

- 업무 변경 이력과 감사 근거를 보존한다.
- 긴 stream replay는 snapshot 없이는 느리다.
- stream id와 expected version unique constraint를 둔다.

## 개념 설명

event store는 aggregate의 상태 변경을 append-only event stream으로 저장하고 현재 상태를 replay해 재구성하는 저장소다.

stream별 expected version을 조건으로 append해 optimistic concurrency를 보장하고 global position을 projection checkpoint로 제공한다.

## 예시

```text
append stream=order-42 expected version=7
event=OrderPaid schema_version=2
result stream version=8 global_position=10421
```

event는 과거 사실이므로 수정·삭제 대신 보정 event를 추가하며 오래된 schema를 영구적으로 읽을 upcaster 전략이 필요하다.

## 면접 답변 예시

> Event store는 aggregate의 변경 사실을 append-only stream에 저장하고 replay로 현재 상태를 재구성하는 저장소입니다. Append 때 expected version을 조건으로 걸어 같은 aggregate의 동시 command를 감지하고 event 저장과 global position 발급을 원자적으로 처리하겠습니다. Event는 과거 사실이므로 수정 대신 보정 event를 추가하고 schema version·upcaster를 실제 오래된 fixture로 계속 검증합니다. 긴 stream에는 position을 포함한 snapshot을 사용하되 원본 event와 대조하며 개인정보 삭제 요구는 암호화 key 폐기나 별도 민감정보 참조처럼 처음부터 정책을 설계합니다.

## 장점

- projection을 replay해 새 read model을 만든다.

## 단점

- 과거 event schema 변경이 영구 호환 부담이 된다.

## 주의사항 / 실무 팁

- snapshot은 event position과 함께 검증한다.
