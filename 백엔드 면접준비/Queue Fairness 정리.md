# Queue Fairness 정리

## 핵심 요약

- 큰 tenant의 batch가 작은 tenant의 작업을 막는 것을 줄인다.
- 공정성을 높이면 전체 throughput이 줄 수 있다.
- tenant별 oldest age와 processed share를 같이 본다.

## 개념 설명

Queue Fairness는 여러 tenant, 우선순위, 작업 종류가 같은 worker를 쓸 때 특정 집단이 처리량을 독점하지 않게 하는 큐 정책이다.

per-tenant queue, weighted fair queue, round-robin polling, quota를 사용해 처리 기회를 나누고 oldest age를 그룹별로 본다.

## 예시

```text
poll order: tenantA, tenantB, tenantC
weights: paid=5, free=1
watch: oldest_age_by_tenant, processed_share
```

공정성은 모든 작업을 같은 속도로 처리한다는 뜻이 아니다. 계약한 weight 안에서 starvation을 막는 것이 목표다.

## 면접 답변 예시

> Queue fairness는 큰 tenant나 높은 유입 그룹이 worker를 독점해 다른 작업이 굶지 않도록 처리 기회를 나누는 정책입니다. Per-tenant queue와 weighted fair polling을 사용하되 message 개수만 같게 나누면 긴 job이 자원을 더 차지하므로 예상 CPU·실행 시간도 weight와 quota에 반영하겠습니다. 각 그룹의 oldest age, processed share와 실제 worker time을 보고 최소 처리 기회를 보장해 starvation을 막습니다. 공정성을 높이면 batch 효율과 전체 throughput이 줄 수 있어 요금제 SLA와 최대 대기 시간을 기준으로 weight를 조정합니다.

## 장점

- 요금제나 우선순위별 처리 share를 설명할 수 있다.

## 단점

- weight 설정이 복잡해 운영자가 이해하기 어려울 수 있다.

## 주의사항 / 실무 팁

- 작업 비용이 큰 job에는 별도 weight나 quota를 둔다.
