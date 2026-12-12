# Database Restore Drill 정리

## 핵심 요약

- 복구 시간 가정을 실제 수치로 검증한다.
- 작은 sample DB는 운영 RTO를 과소평가한다.
- 운영 크기에 가까운 dataset으로 수행한다.

## 개념 설명

restore drill은 실제 backup과 WAL, key, runbook을 사용해 격리 환경에서 database를 복구하고 RPO·RTO를 측정하는 훈련이다.

incident와 같은 권한·network 제약 아래 restore를 실행하고 application smoke test까지 끝난 시간을 RTO, 마지막 복구 transaction 차이를 RPO로 기록한다.

## 예시

```text
start 09:00 detect backup set -> restore -> WAL replay -> smoke test 09:38
measured RTO=38m, recovered through 08:57 -> RPO=3m
```

문서 검토만으로는 누락 credential, 느린 download, 깨진 WAL chain을 발견할 수 없어 실제 data plane 복구가 필요하다.

## 면접 답변 예시

> Database restore drill은 실제 backup, WAL, key와 runbook으로 격리 환경을 복구해 문서가 아니라 복구 능력을 검증하는 훈련입니다. 운영 크기에 가까운 data와 incident 때와 같은 권한·network 제약을 사용하고 download, restore, replay와 application smoke test 시간을 단계별로 기록하겠습니다. 마지막 복구 transaction으로 실제 RPO를, service가 검증을 마친 시점으로 RTO를 측정해 목표와 비교합니다. 누락 credential이나 수동 병목은 owner와 기한을 지정해 고치고 민감한 drill data의 접근·폐기까지 완료해야 훈련을 끝낸 것으로 봅니다.

## 장점

- 사람·권한·도구 의존성의 빈틈을 찾는다.

## 단점

- drill data가 비격리 환경에 노출될 수 있다.

## 주의사항 / 실무 팁

- RPO·RTO 단계별 시간을 자동 기록한다.
