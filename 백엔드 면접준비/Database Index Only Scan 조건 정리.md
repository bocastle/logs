# Database Index Only Scan 조건 정리

## 핵심 요약

- heap random I/O를 크게 줄인다.
- visibility map이 낮으면 heap 방문이 계속된다.
- query column이 index key·INCLUDE에 모두 있는지 본다.

## 개념 설명

index only scan은 query에 필요한 column이 모두 index에 있고 tuple visibility를 index와 visibility map으로 확인할 수 있을 때 heap 접근을 줄이는 scan이다.

PostgreSQL은 all-visible로 표시된 page는 heap을 생략하고 그렇지 않은 page는 MVCC 확인을 위해 heap fetches를 수행한다.

## 예시

```text
EXPLAIN ANALYZE: Index Only Scan using idx_orders_cover
Heap Fetches: 12
visibility map all-visible ratio=98%
```

covering index만 만들었다고 항상 index only가 되는 것은 아니며 update가 많은 table은 all-visible bit가 자주 지워진다.

## 면접 답변 예시

> PostgreSQL index-only scan은 query가 필요한 column을 index가 모두 제공하고 visibility map으로 tuple 가시성을 확인할 수 있을 때 heap 접근을 줄이는 계획입니다. Covering index를 만들었다는 이유만으로 끝내지 않고 `EXPLAIN (ANALYZE, BUFFERS)`의 Heap Fetches와 actual I/O를 확인하겠습니다. Update가 잦으면 all-visible bit가 자주 지워지고 vacuum이 늦으면 heap visit이 늘어 예상 이득이 줄어듭니다. `INCLUDE`로 index가 넓어질 때 write amplification, cache 크기와 vacuum 비용까지 읽기 개선과 함께 측정합니다.

## 장점

- 좁은 index page에서 필요한 row를 반환한다.

## 단점

- 넓은 covering index는 write 비용을 늘린다.

## 주의사항 / 실무 팁

- Heap Fetches와 all-visible ratio를 확인한다.
