# Database Lock Granularity 정리

## 핵심 요약

- row lock은 독립 key의 병렬 처리를 허용한다.
- 큰 granularity는 throughput을 급격히 낮춘다.
- 실제 lock catalog로 획득 범위를 확인한다.

## 개념 설명

lock granularity는 database가 보호하는 범위를 row lock, page lock, table lock처럼 어느 크기로 잡을지 정하는 동시성 단위다.

작은 lock은 concurrent access를 늘리지만 lock metadata와 관리 비용이 커지고, 큰 table lock은 비용은 적어도 무관한 row 작업까지 직렬화한다.

## 예시

```text
row lock: order id=42만 보호
page lock: 같은 page의 여러 row 영향
table lock: orders 전체 DDL/write 조정
```

DB 제품에 따라 lock escalation과 MVCC 동작이 다르므로 isolation level 이름만으로 실제 lock 범위를 단정하지 않는다.

## 면접 답변 예시

> Lock granularity는 row, page나 table처럼 한 lock이 보호하는 데이터 범위입니다. 작은 lock은 독립 row의 동시성을 높이지만 lock 수와 관리 비용이 늘고 큰 lock은 단순한 대신 관련 없는 요청까지 직렬화합니다. DB 제품, isolation과 statement 종류에 따라 실제 lock과 escalation이 다르므로 이름만 보고 추정하지 않고 lock catalog와 wait graph로 확인하겠습니다. 한 transaction이 건드리는 row 수를 제한하고 DDL·batch가 online traffic에서 어떤 table lock과 blocker를 만드는지 운영 전 부하 테스트합니다.

## 장점

- table lock은 schema 변경의 원자적 경계를 제공한다.

## 단점

- 매우 많은 row lock은 memory와 lock manager 비용을 높인다.

## 주의사항 / 실무 팁

- 한 transaction이 잡는 row 수를 제한한다.
