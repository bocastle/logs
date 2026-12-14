# Message Broker Retention 설계 정리

## 핵심 요약

- 장애 복구와 replay 가능 기간을 명확히 할 수 있다.
- retention이 짧으면 복구 전에 메시지가 사라질 수 있다.
- consumer 최대 복구 시간을 retention보다 짧게 유지한다.

## 개념 설명

Message Broker Retention 설계는 broker가 메시지를 얼마나 오래 보관할지 업무 replay, 소비 지연, 저장 비용 기준으로 정하는 일이다.

시간 기반 retention, 크기 기반 retention, DLQ 보관 기간을 나누고, consumer 최대 중단 시간과 감사 요구를 반영한다.

## 예시

```text
main topic retention=7d
retry topic retention=3d
DLQ retention=30d
alert if consumer_lag_age > retention * 0.8
```

retention은 무한 보관이 아니다. 느린 consumer와 replay 요구가 retention window 안에 들어오는지 확인해야 한다.

## 면접 답변 예시

> Message broker retention은 consumer가 replay할 수 있는 시간과 broker storage 비용 사이의 계약입니다. Topic별 최대 장애·복구 시간, lag age와 감사 요구를 기준으로 time·size limit을 정하고 둘 중 먼저 도달한 정책이 데이터를 지울 수 있다는 점을 확인하겠습니다. Main, retry와 DLQ는 사용 목적과 owner가 달라 보관 기간·알림·삭제 승인을 분리합니다. Lag age가 retention에 가까워지기 전에 경보를 내고 장기 감사는 broker를 무한히 키우지 않고 검증 가능한 object storage archive로 옮깁니다.

## 장점

- broker disk 비용을 topic별로 제어할 수 있다.

## 단점

- 너무 길면 broker disk와 복제 비용이 커진다.

## 주의사항 / 실무 팁

- retention window의 80%에 가까운 lag age를 알림으로 둔다.
