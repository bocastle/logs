# Incident Postmortem과 장애 복구 학습 정리

## 핵심 요약

- 장애 대응 지식을 팀 자산으로 남길 수 있다.
- 비난 중심 회고는 중요한 사실 공유를 막는다.
- 타임라인은 로그와 알림 시각으로 검증한다.

## 개념 설명

Incident Postmortem은 장애 후 원인, 영향, 탐지, 대응, 재발 방지 과제를 사실 중심으로 정리하는 학습 절차다.

타임라인(timeline), 고객 영향, 감지 지표, 완화 조치, root cause, action item owner와 due date를 남기고 비난보다 시스템 개선에 집중한다.

## 예시

```text
10:02 alert fired
10:07 rollback started
10:15 error rate recovered
action item: add gateway timeout alert, owner=platform, due=2026-07-31
```

action item에 owner와 due date가 없으면 회고 문서가 실제 재발 방지로 이어지기 어렵다.

## 면접 답변 예시

> Incident postmortem은 사람을 탓하는 문서가 아니라 장애가 가능했던 system 조건과 복구 판단을 증거로 재구성하는 학습 과정입니다. Alert, log와 변경 기록으로 timeline을 맞추고 고객 영향, 탐지 지연, 완화가 효과를 낸 시점과 contributing factor를 분리하겠습니다. Action item은 막연한 주의가 아니라 owner, due date와 완료를 증명할 test·metric이 있는 소수 항목으로 정합니다. 후속 review에서 실제 완료와 recurrence 지표를 확인하고 고객 공지와 내부 영향 수치가 어긋나지 않게 합니다.

## 장점

- 탐지와 복구 시간을 수치로 개선할 수 있다.

## 단점

- 영향 범위를 과소평가하면 우선순위가 낮아진다.

## 주의사항 / 실무 팁

- 고객 영향과 내부 지표를 함께 기록한다.
