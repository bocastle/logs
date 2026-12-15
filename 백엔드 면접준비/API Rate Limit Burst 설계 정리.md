# API Rate Limit Burst 설계 정리

## 핵심 요약

- 사용자 화면의 짧은 동시 호출을 과도하게 막지 않는다.
- bucket이 너무 크면 장애 순간에 upstream이 한꺼번에 눌린다.
- 실제 p95 동시 요청 패턴으로 bucket size를 잡는다.

## 개념 설명

API Rate Limit Burst는 평균 한도는 지키면서 짧은 순간의 요청 몰림을 어느 정도 허용하는 설정이다.

token bucket에서 refill rate는 지속 처리량, bucket size는 순간 burst 허용량으로 두고 비싼 엔드포인트는 더 작은 bucket을 사용한다.

## 예시

```text
refill_rate = 50 requests/min
bucket_size = 100
cost(/export) = 10 tokens
```

`cost`를 두면 단순 요청 수가 아니라 API 자원 비용에 맞춰 burst를 제한할 수 있다.

## 면접 답변 예시

> Rate limit burst는 평균 처리량은 제한하면서 화면 진입처럼 짧게 몰리는 정상 요청을 token bucket 크기만큼 허용하는 설계입니다. Refill rate는 지속 가능한 throughput, bucket size는 upstream이 견딜 순간 동시성으로 정하고 export 같은 비싼 endpoint에는 token cost를 높이겠습니다. 여러 gateway가 local bucket을 각각 가지면 전체 burst가 node 수만큼 커질 수 있어 global budget과 local 보호 한도의 관계를 명시합니다. 429에는 안정적인 error code와 `Retry-After`를 제공하고 reject 비율, bucket depletion과 upstream saturation을 실제 p95 traffic으로 검증합니다.

## 장점

- 평균 트래픽은 인프라 용량 안에 묶을 수 있다.

## 단점

- 분산 노드별 bucket만 있으면 전체 burst가 배로 커진다.

## 주의사항 / 실무 팁

- 전역 limiter와 로컬 limiter의 관계를 문서화한다.
