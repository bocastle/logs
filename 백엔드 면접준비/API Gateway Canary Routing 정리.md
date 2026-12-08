# API Gateway Canary Routing 정리

## 핵심 요약

- 새 버전의 실제 트래픽 영향을 작게 시작할 수 있다.
- stateful 요청이 버전 사이를 오가면 사용자 경험이 흔들릴 수 있다.
- canary cohort와 stickiness 기준을 정한다.

## 개념 설명

API Gateway Canary Routing은 일부 트래픽만 새 upstream이나 버전으로 보내 위험을 제한하며 배포를 검증하는 방식이다.

gateway는 비율, tenant, header, client id 기준으로 route를 나누고 error rate와 latency가 기준을 넘으면 자동 또는 수동 rollback한다.

## 예시

```text
/orders -> v2 weight 5%
only tenant=t1 or header X-Canary=true
rollback if 5xx > 1% for 5m
```

비율 canary와 특정 tenant canary를 나누면 무작위 검증과 의도적 조기 검증을 함께 운영할 수 있다.

## 면접 답변 예시

> API gateway canary routing은 실제 요청의 일부만 새 upstream으로 보내 작은 영향 범위에서 배포를 검증하는 방식입니다. 무작위 비율뿐 아니라 tenant·client cohort를 안정적으로 고정해 한 사용자 session이 버전 사이를 오가지 않게 하겠습니다. Canary 전용 error, latency와 business metric을 baseline과 같은 traffic 특성으로 비교하고 최소 sample, 지속 시간과 자동 중단 기준을 정합니다. Route를 되돌려도 DB schema나 event가 비호환이면 복구되지 않으므로 expand-contract와 양방향 호환을 먼저 확보하고 canary routing 결과를 audit합니다.

## 장점

- 문제 발생 시 gateway route만 되돌릴 수 있다.

## 단점

- canary 지표를 전체 지표에 섞으면 작은 오류가 묻힌다.

## 주의사항 / 실무 팁

- canary 전용 error rate, latency, business metric을 본다.
