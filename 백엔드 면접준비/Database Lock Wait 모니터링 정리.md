# Database Lock Wait 모니터링 정리

## 핵심 요약

- 사용자 지연을 만든 blocker SQL을 바로 찾는다.
- 모니터링 query 자체가 너무 자주 catalog를 읽을 수 있다.
- lock wait 임계값을 업무 latency보다 짧게 둔다.

## 개념 설명

lock wait monitoring은 기다리는 session, 보유한 blocker, resource, 대기 시간을 연결해 database 경합을 관찰하는 작업이다.

PostgreSQL에서는 pg_stat_activity와 pg_locks, pg_blocking_pids를 조합해 waiter에서 blocker SQL과 transaction 시작 시각까지 추적한다.

## 예시

```sql
SELECT pid, wait_event, pg_blocking_pids(pid) AS blockers, query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

현재 대기 수만 보면 짧고 빈번한 경합을 놓치므로 total lock wait, p95 wait, blocker transaction age를 함께 집계한다.

## 면접 답변 예시

> Database lock wait 모니터링은 기다리는 session만 세는 것이 아니라 blocker, lock resource와 transaction 시작 시각을 연결해 지연의 원인을 찾는 작업입니다. Total wait, p95와 blocker transaction age를 application trace ID와 묶어 짧고 반복적인 경합도 확인하겠습니다. 오래됐다는 이유만으로 blocker를 바로 종료하면 중요한 업무 transaction과 큰 rollback을 만들 수 있어 owner, 실행 단계와 예상 rollback 비용을 먼저 확인합니다. 임계치를 넘으면 query cancel, connection 종료나 traffic 차단 중 가장 작은 조치를 선택하고 민감한 SQL과 bind 값은 수집 단계에서 마스킹합니다.

## 장점

- lock 종류와 resource별 경합 추세를 본다.

## 단점

- query text에 민감한 bind 값이 노출될 수 있다.

## 주의사항 / 실무 팁

- blocker age와 application trace id를 연결한다.
