# Database Capacity Planning 정리

## 핵심 요약

- 증설 시점을 사용자 지연 전에 예측한다.
- 평균 기반 모델은 burst와 tail latency를 놓친다.
- peak QPS·p95 service time으로 concurrency를 계산한다.

## 개념 설명

database capacity planning은 예상 QPS, 동시 transaction, working set, storage growth를 CPU·memory·I/O·max_connections 한계와 비교해 여유를 정하는 작업이다.

Little's Law의 concurrency = throughput × response time으로 필요한 active connection을 추정하고 instance 수 전체 pool 합이 DB max_connections 예산을 넘지 않게 배분한다.

## 예시

```text
peak throughput=1200 tx/s, DB response=40ms
Little's Law -> active concurrency≈48
80 pods x pool 10=800 connections; DB max_connections=600 -> budget 초과
```

평균 QPS가 아니라 peak, checkpoint·backup 같은 background load, failover 때 replica 용량과 성장률을 함께 계산해야 한다.

## 면접 답변 예시

> Database capacity planning은 peak workload와 성장률을 CPU, memory, I/O, storage와 connection 한계에 대입해 증설 시점을 미리 정하는 작업입니다. Little's Law로 throughput과 DB service time에서 active concurrency를 추정하되 queue wait, p95와 burst를 별도로 포함하겠습니다. 모든 application instance의 pool 합, checkpoint·backup·vacuum 같은 background load와 data growth가 cache hit·WAL·restore 시간에 미치는 영향도 계산합니다. Primary 한 대를 잃은 뒤 남은 node가 peak를 감당하는 failover capacity와 headroom을 운영 크기 부하 테스트로 검증하고 예측과 실제 차이를 정기 갱신합니다.

## 장점

- 서비스별 connection과 IOPS budget을 합의한다.

## 단점

- max_connections 증설은 CPU·memory 병목을 악화시킬 수 있다.

## 주의사항 / 실무 팁

- 최소 30% headroom과 failover capacity를 부하 테스트한다.
