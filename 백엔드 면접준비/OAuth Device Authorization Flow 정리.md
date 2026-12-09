# OAuth Device Authorization Flow 정리

## 핵심 요약

- 입력 장치가 제한된 환경에서도 OAuth 로그인을 제공한다.
- user_code phishing에 사용자가 속을 수 있다.
- verification 화면에 앱 이름과 권한 scope를 명확히 보여 준다.

## 개념 설명

OAuth Device Authorization Flow는 TV나 CLI처럼 브라우저 입력이 어려운 기기에서 별도 화면으로 사용자가 승인하는 흐름이다.

기기는 `device_code`와 `user_code`를 받고 사용자는 verification URI에서 로그인하며, 기기는 정해진 interval로 token endpoint를 polling한다.

## 예시

```text
device shows user_code=ABCD-EFGH
user visits verification_uri
device polls token endpoint every interval
```

`interval`을 지키지 않으면 authorization server가 slow_down 오류로 polling을 늦추게 할 수 있다.

## 면접 답변 예시

> OAuth Device Authorization Flow는 TV나 CLI처럼 입력이 불편한 기기가 별도 browser에서 사용자 승인을 받는 방식입니다. 기기는 `device_code`, 사람이 입력할 `user_code`, verification URI와 polling interval을 받고 비밀번호 자체는 다루지 않습니다. Token endpoint에서는 `authorization_pending`이면 정해진 간격을 유지하고 `slow_down`이면 간격을 늘리며 승인 거부와 만료는 즉시 종료하겠습니다. Verification 화면에 app 이름과 scope를 명확히 보여 phishing을 줄이고 code 만료, 기기 취소와 polling rate를 서버·client 양쪽에서 제한합니다.

## 장점

- 사용자 비밀번호를 기기에 직접 입력하지 않아도 된다.

## 단점

- polling이 과하면 token endpoint 부하가 커진다.

## 주의사항 / 실무 팁

- polling interval과 slow_down 처리를 클라이언트에 구현한다.
