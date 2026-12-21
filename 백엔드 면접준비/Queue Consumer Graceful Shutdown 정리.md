# Queue Consumer Graceful Shutdown 정리

## 핵심 요약

- rolling deploy 중 메시지 손실과 중복을 줄일 수 있다.
- grace period가 짧으면 처리 중 메시지가 중복된다.
- SIGTERM에서 먼저 polling을 멈춘다.

## 개념 설명

Queue Consumer Graceful Shutdown은 consumer 종료 시 새 메시지 수신을 멈추고 처리 중인 메시지를 안전하게 끝내거나 재노출시키는 절차다.

SIGTERM을 받으면 poll을 중단하고 in-flight 작업을 deadline 안에 완료한 뒤 ack/commit한다. 끝내지 못한 작업은 visibility timeout이나 nack으로 다시 처리되게 한다.

## 예시

```text
SIGTERM -> stop polling
wait in_flight <= 0 or 25s
commit offsets / ack messages
exit before pod grace period
```

종료 순간이 commit 누락과 중복 처리의 주요 원인이다. 배포 grace period와 처리 timeout을 맞춰야 한다.

## 면접 답변 예시

> Queue consumer graceful shutdown은 종료 신호 뒤 새 message 수신을 멈추고 이미 받은 작업을 정해진 deadline 안에서 정리하는 절차입니다. Readiness를 내려 traffic과 새 assignment를 줄이고 polling을 중단한 뒤 in-flight 작업이 완료될 때까지 기다리겠습니다. 성공한 message까지만 ack·offset commit하고 끝내지 못한 작업은 visibility timeout이나 nack으로 다시 노출되게 하며 재처리는 멱등해야 합니다. Drain deadline은 pod grace period보다 짧게 두고 배포 중 in-flight, forced exit, commit failure와 duplicate 처리율을 측정합니다.

## 장점

- in-flight 작업 상태를 보고 안전하게 종료한다.

## 단점

- 종료 대기가 너무 길면 배포가 멈추거나 강제 종료된다.

## 주의사항 / 실무 팁

- pod termination grace period보다 짧은 drain deadline을 둔다.
