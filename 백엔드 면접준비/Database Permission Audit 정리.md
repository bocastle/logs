# Database Permission Audit 정리

## 핵심 요약

- 과도한 권한과 오래된 계정을 발견한다.
- catalog snapshot에 민감한 identity 정보가 포함된다.
- permission audit 결과를 owner에게 확인받는다.

## 개념 설명

database permission audit는 login, role membership, object GRANT, default privilege를 수집해 승인된 최소 권한 기준과 비교하는 통제다.

direct grant와 inherited role을 전개해 effective permission을 계산하고 owner, superuser, BYPASSRLS 같은 우회 권한을 별도로 표시한다.

## 예시

```text
principal=report_service
role membership=[app_read, legacy_admin]
effective GRANT includes UPDATE orders -> policy mismatch
```

role 이름 목록만 보면 nested membership과 PUBLIC 권한을 놓치므로 실제 object별 effective privilege를 감사해야 한다.

## 면접 답변 예시

> Database permission audit은 role 이름만 나열하지 않고 direct grant, nested membership, `PUBLIC`, default privilege와 owner·superuser·BYPASSRLS를 펼쳐 effective 권한을 확인하는 작업입니다. 승인된 최소 권한 기준과 비교해 principal별 owner, 목적과 만료 시점을 확인하고 변경 이력도 같은 증거에 연결하겠습니다. 사용 log가 없다는 사실만으로 권한이 불필요하다고 단정하지 않고 batch·migration schedule과 담당자 확인을 거쳐 단계적으로 revoke합니다. 변경 전후 실제 query를 검증하고 장애 대응용 break-glass 계정은 평상시 비활성, 짧은 승인과 별도 감사를 적용합니다.

## 장점

- role 변경 이력을 승인 기록과 대조한다.

## 단점

- nested role 계산 누락은 false negative를 만든다.

## 주의사항 / 실무 팁

- GRANT·role membership·PUBLIC·default privilege를 모두 포함한다.
