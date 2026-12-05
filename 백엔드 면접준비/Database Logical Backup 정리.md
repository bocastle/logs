# Database Logical Backup 정리

## 핵심 요약

- 특정 schema나 table을 선택 복구한다.
- 대용량 database 복구가 물리 backup보다 느리다.
- pg_dump와 global role export 범위를 문서화한다.

## 개념 설명

logical backup은 database object와 row를 SQL 또는 논리 형식으로 export해 물리 page layout과 독립적으로 복원하는 백업이다.

PostgreSQL pg_dump는 consistent snapshot에서 schema와 data를 추출하고 pg_restore는 object dependency에 따라 table, data, index, constraint를 재구성한다.

## 예시

```bash
pg_dump --format=custom --dbname=app --file=app.dump
pg_restore --jobs=8 --dbname=restore_test app.dump
```

pg_dump는 cluster 전체 role과 tablespace를 모두 담지 않으며 큰 database에서는 dump 시간과 restore index build가 길어질 수 있다.

## 면접 답변 예시

> Logical backup은 table, schema와 row를 논리 형식으로 export해 특정 object를 선택 복구하거나 다른 storage layout으로 옮길 때 유용합니다. PostgreSQL `pg_dump`는 database snapshot을 일관되게 추출하지만 cluster role과 tablespace 같은 global object, 필요한 extension과 운영 설정은 별도로 준비해야 합니다. 대용량 DB에서는 data load와 index·constraint 재생성이 오래 걸리므로 실제 크기의 병렬 `pg_restore`로 시간, disk와 실패 재개 절차를 측정하겠습니다. 복원 뒤 schema, row count, sequence와 application query를 검증하고 연속적인 PITR이 필요하면 physical backup과 WAL archive를 함께 사용합니다.

## 장점

- 다른 storage layout이나 DB version으로 이동하기 쉽다.

## 단점

- role·extension·global object가 빠질 수 있다.

## 주의사항 / 실무 팁

- 병렬 pg_restore 시간과 disk를 실제 측정한다.
