# Database Failover Test 정리

## 핵심 요약

- 문서상의 자동 failover가 실제 동작하는지 확인한다.
- fencing 실패는 두 primary를 만든다.
- network partition과 process crash를 각각 시험한다.

## 개념 설명

database failover test는 primary 장애를 주입해 replica promotion, old primary fencing, client reconnect, 데이터 일관성과 RTO를 실제 검증하는 훈련이다.

write workload와 canary row를 실행한 채 primary를 차단하고 quorum이 새 primary를 승격한 뒤 connection pool과 DNS가 새 endpoint로 전환되는 시간을 측정한다.

## 예시

```text
t=0 primary network isolated
t=12s old primary fenced
t=18s replica promotion complete
t=31s clients write success -> measured RTO=31s
```

process kill만 시험하면 network partition에서 old primary가 계속 write하는 split-brain 위험을 검증하지 못한다.

## 면접 답변 예시

> Database failover test는 process crash뿐 아니라 network partition을 주입해 old primary fencing, replica promotion과 client recovery가 실제로 안전한지 검증하는 훈련입니다. Write canary를 계속 보내 acknowledged transaction 중 무엇이 새 primary에 남았는지 확인하고 promotion 시점의 lag로 실제 RPO를 계산하겠습니다. DNS·proxy와 connection pool이 새 endpoint로 바뀌는 시간, retry 중복과 첫 성공 write까지를 RTO 단계로 나눠 기록합니다. 두 primary가 동시에 write할 수 없는지 먼저 증명하고 RPO가 허용치를 넘거나 fencing이 불명확하면 자동 promotion을 중단하는 기준을 둡니다.

## 장점

- client pool과 retry의 복구 시간을 측정한다.

## 단점

- retry가 중복 transaction을 생성할 수 있다.

## 주의사항 / 실무 팁

- promotion 전에 old primary fencing을 검증한다.
