# API Gateway Request Transformation 정리

## 핵심 요약

- 내부 서비스 변경을 외부 계약과 분리할 수 있다.
- 변환 규칙이 많아지면 실제 계약을 이해하기 어려워진다.
- 변환 전후 예제를 계약 테스트에 넣는다.

## 개념 설명

API Gateway Request Transformation은 외부 요청을 내부 서비스가 기대하는 header, path, body 형식으로 변환하는 gateway 기능이다.

gateway는 version별 path rewrite, header 추가·제거, field rename을 수행하되 보안 결정에 필요한 원본 정보는 검증된 형태로 전달한다.

## 예시

```text
external: /v1/users/7
gateway rewrite: /internal/accounts/7
add: X-Api-Version: v1
remove: X-User-Role from client
```

클라이언트가 보낸 권한 헤더는 제거하고 gateway가 검증한 값만 내부로 전달해야 헤더 위조를 막을 수 있다.

## 면접 답변 예시

> API gateway request transformation은 외부 계약을 유지하면서 내부 path, header나 body 형식을 제한적으로 바꾸는 호환 계층입니다. Client가 보낸 identity·role header는 제거하고 gateway가 검증해 만든 값만 allowlist로 전달해 권한 위조를 막겠습니다. Field rename이나 default 주입은 데이터 의미를 바꿀 수 있으므로 변환 전후 payload와 error mapping을 contract test로 고정하고 민감한 body는 log에 남기지 않습니다. 변환 규칙마다 owner, 사용 client와 제거 날짜를 두어 gateway가 영구적인 업무 로직 계층이 되지 않게 합니다.

## 장점

- 버전 migration 중 호환 layer를 둘 수 있다.

## 단점

- body 변환 오류가 데이터 의미를 바꿀 수 있다.

## 주의사항 / 실무 팁

- 권한·identity 관련 헤더는 allowlist로만 전달한다.
