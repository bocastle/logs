# Database Replication Conflict 정리

## 핵심 요약

- conflict 종류로 replay 지연 원인을 구분한다.
- 긴 query가 취소돼 보고서가 실패한다.
- pg_stat_database_conflicts를 유형별로 본다.

## 개념 설명

PostgreSQL replication conflict는 hot standby query가 필요로 하는 row version이나 lock 상태와 primary WAL replay가 충돌하는 상황이다.

primary VACUUM의 cleanup WAL을 replay해야 하는데 standby snapshot이 old tuple을 보고 있으면 max_standby_streaming_delay 뒤 canceling statement 오류로 query를 종료한다.

## 예시

```text
standby long SELECT holds old snapshot
primary VACUUM removes dead tuples
WAL replay waits -> recovery conflict
ERROR: canceling statement due to conflict with recovery
```

hot_standby_feedback는 cleanup conflict를 줄이지만 primary xmin을 붙잡아 dead tuple과 bloat를 늘리는 교환 비용이 있다.

## 면접 답변 예시

> PostgreSQL standby conflict는 read query가 필요로 하는 snapshot이나 lock과 primary WAL replay가 충돌해 복제 적용 또는 query 중 하나가 기다리는 상황입니다. `pg_stat_database_conflicts` 유형, canceled query와 replay lag를 함께 보고 어떤 workload가 영향을 받는지 찾겠습니다. `max_standby_streaming_delay`를 늘리면 query는 살지만 stale read가 커지고 `hot_standby_feedback`는 cleanup conflict를 줄이는 대신 primary의 dead tuple과 bloat를 늘릴 수 있습니다. 긴 분석은 전용 replica로 격리하고 feedback을 쓸 때는 xmin age, dead tuple과 slot 지연까지 같은 경보에 둡니다.

## 장점

- standby query와 복제 최신성의 우선순위를 조정한다.

## 단점

- delay를 늘리면 replication lag와 stale read가 커진다.

## 주의사항 / 실무 팁

- 긴 분석 query는 전용 replica로 보낸다.
