# Database Statistics Refresh 정리

## 핵심 요약

- 변경된 분포를 optimizer에 반영한다.
- sample이 작은 rare value를 놓칠 수 있다.
- backfill 뒤 영향 column을 즉시 ANALYZE한다.

## 개념 설명

statistics refresh는 ANALYZE가 table sample을 다시 읽어 row count, distinct, null fraction, histogram을 optimizer catalog에 갱신하는 작업이다.

autovacuum의 auto-analyze threshold를 넘으면 자동 실행되지만 큰 backfill이나 편향 변화 뒤에는 수동 ANALYZE로 plan 선택 근거를 즉시 새로 만들 수 있다.

## 예시

```sql
ANALYZE VERBOSE orders;
SELECT last_analyze, last_autoanalyze, n_mod_since_analyze
FROM pg_stat_user_tables WHERE relname='orders';
```

ANALYZE는 data를 고치지 않고 estimate를 바꾸므로 refresh 직후 query plan이 바뀔 수 있어 상위 SQL의 latency를 관찰한다.

## 면접 답변 예시

> PostgreSQL statistics refresh는 `ANALYZE`가 sample을 읽어 row count, distinct, null fraction과 value 분포를 optimizer에 다시 알려 주는 작업입니다. 대량 backfill이나 특정 column의 skew가 바뀐 뒤 auto-analyze threshold만 기다리지 않고 영향 table·column을 분석하겠습니다. Refresh 자체가 data를 바꾸지는 않지만 estimate와 join order가 달라져 plan regression이 생길 수 있어 주요 SQL의 estimated·actual rows, plan과 p95를 전후 비교합니다. Rare value나 correlated column을 계속 잘못 추정하면 statistics target과 extended statistics를 검토하되 analyze I/O와 catalog 크기도 함께 측정합니다.

## 장점

- cardinality estimate와 join order를 개선한다.

## 단점

- 새 statistics가 예상 못 한 plan regression을 만든다.

## 주의사항 / 실무 팁

- n_mod_since_analyze와 autovacuum threshold를 조정한다.
