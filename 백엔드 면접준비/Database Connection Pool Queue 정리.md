# Database Connection Pool Queue 정리

## 핵심 요약

- 짧은 connection 사용 spike를 흡수한다.
- 긴 queue는 이미 만료된 요청까지 DB에 보낸다.
- pending 수와 queue wait에 상한을 둔다.

## 개념 설명

connection pool queue는 요청 thread가 사용 가능한 connection을 얻기 위해 pending 상태로 기다리는 제한 대기열이다.

active가 pool max에 도달하면 새 borrower가 queue에 들어가고 connection 반환 또는 queue wait timeout까지 FIFO나 pool 정책 순서로 대기한다.

## 예시

```text
max pool=40 active=40 idle=0
pool queue pending=25 queue wait p95=620ms
checkout timeout=1000ms -> 7 failures/min
```

무제한 pending queue는 DB 처리량을 늘리지 못한 채 request latency와 memory만 쌓으므로 queue bound와 backpressure가 필요하다.

## 면접 답변 예시

> Connection pool queue는 모든 connection이 사용 중일 때 borrower가 기다리는 제한된 대기열이며 DB 처리량을 늘리는 장치는 아닙니다. Pending 수와 queue wait에 상한을 두고 남은 request deadline으로 query와 응답을 끝낼 수 없으면 checkout 전에 빠르게 거부하겠습니다. Pool을 키우면 잠깐 대기는 줄어도 전체 instance 합계가 DB `max_connections`와 CPU를 넘길 수 있어 query latency·DB load와 함께 capacity를 계산합니다. Timeout이나 client 취소가 난 waiter를 queue에서 제거하는지, overload 때 memory와 tail latency가 bounded한지 부하 테스트합니다.

## 장점

- queue wait로 pool 포화 정도를 직접 측정한다.

## 단점

- FIFO head에 느린 요청이 있으면 tail latency가 늘 수 있다.

## 주의사항 / 실무 팁

- 남은 request deadline보다 긴 대기는 즉시 거부한다.
