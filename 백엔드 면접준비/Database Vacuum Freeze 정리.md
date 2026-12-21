# Database Vacuum Freeze 정리

## 핵심 요약

- XID wraparound로 인한 database 정지를 막는다.
- 큰 table의 aggressive scan이 I/O를 포화시킨다.
- relfrozenxid age를 강한 임계값으로 알림화한다.

## 개념 설명

VACUUM FREEZE는 오래된 PostgreSQL transaction id를 FrozenXID로 표시해 32-bit XID wraparound 뒤에도 tuple visibility를 안전하게 유지하는 작업이다.

table의 relfrozenxid age가 autovacuum_freeze_max_age에 가까워지면 aggressive vacuum이 page를 scan해 충분히 오래된 xmin을 freeze한다.

## 예시

```sql
SELECT relname, age(relfrozenxid)
FROM pg_class WHERE relkind='r'
ORDER BY age(relfrozenxid) DESC;
VACUUM (FREEZE, VERBOSE) critical_table;
```

wraparound 방지 autovacuum은 설정상 비용 제한을 무시하고 반드시 진행될 수 있어 age가 임계점에 닿기 전에 여유 있게 관리해야 한다.

## 면접 답변 예시

> PostgreSQL vacuum freeze는 오래된 transaction ID를 frozen 상태로 표시해 XID wraparound 때 tuple visibility가 뒤집히는 일을 막습니다. Database와 table의 frozen XID age를 `autovacuum_freeze_max_age`보다 충분히 이른 임계치에서 경보로 보고 wraparound autovacuum이 강제로 몰리기 전에 처리하겠습니다. Long transaction, prepared transaction과 replication slot의 xmin이 freeze·cleanup horizon을 막는지 먼저 확인하고 disk와 I/O 여유를 확보합니다. 수동 `VACUUM FREEZE`를 무작정 동시에 실행하지 않고 가장 위험한 table부터 progress, read latency와 replica lag를 보며 속도를 조절합니다.

## 장점

- 오래된 tuple visibility를 영구화한다.

## 단점

- 장기 transaction이 freeze 가능 horizon을 막는다.

## 주의사항 / 실무 팁

- 장기 transaction과 replication slot xmin을 제거한다.
