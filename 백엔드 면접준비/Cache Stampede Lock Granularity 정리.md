# Cache Stampede Lock Granularity 정리

## 핵심 요약

- 동시 miss가 원본으로 몰리는 것을 막을 수 있다.
- lock 범위가 넓으면 정상 요청까지 직렬화된다.
- lock key를 cache key와 같은 단위로 시작해 필요 시 묶는다.

## 개념 설명

Cache Stampede Lock Granularity는 cache miss 때 원본 재계산을 한 요청만 하도록 잠금을 걸 때 lock key 범위를 어디까지 좁힐지 정하는 문제다.

전체 기능 lock은 안전하지만 병렬성을 죽이고, item별 lock은 효율적이지만 key 수와 timeout 관리가 필요하다.

## 예시

```text
lock key = cache:lock:product:42
SET lock NX PX 3000
winner refreshes cache
losers serve stale or wait 100ms
```

lock은 stampede를 줄이지만 잘못 잡으면 새로운 병목이 된다. 데이터 단위와 계산 비용에 맞춰 granularity를 정해야 한다.

## 면접 답변 예시

> Cache stampede lock은 같은 key의 동시 miss 중 한 요청만 origin을 갱신하게 하는 single-flight 장치입니다. Lock key는 cache key와 같은 단위로 시작해 무관한 item을 직렬화하지 않고, 획득할 때 random owner token과 TTL을 함께 저장하겠습니다. 작업이 TTL보다 길어지면 이전 refresher와 새 owner가 겹칠 수 있으므로 결과에는 version을 확인하고 unlock도 token이 같은 owner만 수행해야 합니다. Loser는 짧게 기다리거나 허용된 stale 값을 사용하며 lock wait, refresh duration·error와 stale served 비율로 TTL과 granularity를 조정합니다.

## 장점

- item별 lock으로 필요한 병렬성을 유지할 수 있다.

## 단점

- lock timeout이 길면 장애 후 회복이 늦다.

## 주의사항 / 실무 팁

- lock wait time과 refresh error를 지표로 둔다.
