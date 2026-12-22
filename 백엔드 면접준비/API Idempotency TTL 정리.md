# API Idempotency TTL 정리

## 핵심 요약

- 재시도 안전성을 제공하면서 저장소 크기를 제한할 수 있다.
- TTL이 너무 짧으면 느린 재시도가 중복 실행될 수 있다.
- API별 retry window를 기준으로 TTL을 다르게 둔다.

## 개념 설명

API Idempotency TTL은 idempotency key와 저장된 응답을 얼마 동안 재사용 가능한 계약으로 유지할지 정하는 값이다.

TTL은 클라이언트 재시도 기간, 결제사 중복 방지 창, 저장 비용, 개인정보 보존 정책을 함께 보고 `expires_at`으로 관리한다.

## 예시

```text
key scope: POST /payments
ttl: 24h
expires_at reached -> key can be purged
late retry -> 409 IDEMPOTENCY_KEY_EXPIRED
```

만료 후 같은 key를 조용히 새 요청으로 처리하면 사용자는 오래된 재시도가 새 결제로 실행됐는지 알기 어렵다.

## 면접 답변 예시

> Idempotency TTL은 같은 key의 재시도를 기존 결과로 돌려줄 보장 기간입니다. Client의 최대 retry·offline 기간, 외부 provider 중복 방지 창과 개인정보 보존을 기준으로 API별 TTL을 정하겠습니다. Key는 principal·method·route 범위로 묶고 request hash가 다르면 충돌로 거부하며 처리 중, 완료와 실패 상태를 구분해 동시 요청도 한 번만 실행합니다. 만료 뒤 같은 key를 새 작업으로 조용히 실행하지 않고 안정적인 expired code를 반환하며 purge는 완료 상태와 감사 보존을 확인한 뒤 수행합니다.

## 장점

- 외부 provider의 중복 방지 창과 내부 정책을 맞출 수 있다.

## 단점

- TTL이 너무 길면 민감 응답과 저장 비용이 누적된다.

## 주의사항 / 실무 팁

- 만료된 key 재사용은 명확한 오류 코드로 응답한다.
