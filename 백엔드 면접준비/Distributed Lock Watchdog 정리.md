# Distributed Lock Watchdog 정리

## 핵심 요약

- 긴 작업 동안 lease를 안전하게 유지한다.
- GC pause가 watchdog과 작업을 함께 멈춘다.
- owner와 token 조건부 renewal을 사용한다.

## 개념 설명

distributed lock watchdog은 owner 작업이 계속 살아 있는 동안 lease TTL을 주기적으로 renewal하는 감시 루프다.

watchdog은 lock key의 owner와 fencing token이 여전히 일치할 때만 expiry를 연장하고 renewal 실패 시 main 작업에 소유권 상실을 통보한다.

## 예시

```text
lease ttl=30s watchdog renewal=10s owner=worker-7 token=201
compare owner+token -> extend expiry
mismatch or repeated timeout -> cancel worker side effects
```

watchdog thread가 application과 같은 stop-the-world pause를 겪으면 renewal이 늦을 수 있어 TTL만 늘리기보다 fencing token을 최종 저장소에서 검증해야 한다.

## 면접 답변 예시

> Distributed lock watchdog은 긴 작업이 살아 있는 동안 lease를 주기적으로 갱신하는 보조 장치이지 소유권을 영구 보장하는 장치는 아닙니다. Renewal은 owner ID와 token이 모두 일치할 때 atomic하게 수행하고 남은 TTL이 안전 구간 아래로 내려가면 main 작업에 즉시 소유권 상실을 알리겠습니다. GC pause나 network partition 뒤 stale worker가 이미 진행 중인 side effect를 멈추지 못할 수 있어 최종 저장소가 fencing token을 검증해야 합니다. Renewal latency, failure와 remaining TTL을 관찰하고 stop-the-world pause, lock store 지연과 새 owner 교체 상황을 fault test로 재현합니다.

## 장점

- owner crash 뒤 TTL로 lock을 회수한다.

## 단점

- stale watchdog이 새 owner lock을 연장할 수 있다.

## 주의사항 / 실무 팁

- renewal latency와 남은 TTL을 모니터링한다.
