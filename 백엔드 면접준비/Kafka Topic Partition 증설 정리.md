# Kafka Topic Partition 증설 정리

## 핵심 요약

- consumer 병렬성을 늘려 처리량을 확장할 수 있다.
- key 기반 순서 보장 범위가 바뀔 수 있다.
- 증설 전 key별 ordering 요구를 확인한다.

## 개념 설명

Kafka Topic Partition 증설은 topic의 병렬 처리 단위를 늘려 producer와 consumer 처리량을 확장하는 작업이다.

partition을 늘리면 새 record의 key hashing 범위가 바뀌고, 기존 key 순서 보장 범위가 달라질 수 있다. consumer 수와 key 설계를 함께 봐야 한다.

## 예시

```text
before: partitions=6, consumers=6
after: partitions=12, consumers=12
check: key ordering impact, rebalance duration, partition skew
```

partition 증설은 되돌리기 어렵다. 처리량만 보고 늘리면 key ordering과 broker file handle 비용을 놓칠 수 있다.

## 면접 답변 예시

> Kafka partition 증설은 consumer 병렬성 상한을 늘리지만 기존 data를 다시 나누는 작업은 아닙니다. Default key partitioning의 partition 수가 바뀌면 같은 key의 새 record가 다른 partition으로 갈 수 있어 전환 전 record와 동시에 처리되며 기대한 순서가 깨질 수 있습니다. Key별 ordering 요구와 producer partitioner를 먼저 확인하고 증설은 쉽게 되돌릴 수 없다는 전제로 consumer 수, broker disk·file handle과 controller 부담을 계산하겠습니다. 변경 직후 rebalance, cold cache, partition skew와 lag 회복 시간을 보고 실제 throughput 병목이 consumer인지 검증합니다.

## 장점

- partition별 lag를 분산할 기회를 만든다.

## 단점

- partition 수가 많아지면 broker metadata와 file 비용이 늘어난다.

## 주의사항 / 실무 팁

- partition skew와 broker disk/file handle 여유를 본다.
