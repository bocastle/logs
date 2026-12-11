# API Gateway Header Normalization 정리

## 핵심 요약

- 서비스마다 header 해석이 달라지는 문제를 줄인다.
- 필요한 header를 제거하면 기존 client가 깨질 수 있다.
- 신뢰 proxy 목록과 forwarded header 재작성 규칙을 문서화한다.

## 개념 설명

API Gateway Header Normalization은 중복, 대소문자, 공백, proxy header를 일관된 규칙으로 정리해 downstream 해석 차이를 줄이는 작업이다.

gateway는 신뢰할 수 없는 forwarded header를 제거하거나 재작성하고, 인증·routing에 쓰는 header는 canonical 형태로만 전달한다.

## 예시

```text
drop incoming X-Forwarded-For
set X-Forwarded-For = client_ip
canonicalize Authorization and X-Request-Id
```

외부 `X-Forwarded-For`를 그대로 믿으면 IP 기반 rate limit이나 audit log가 쉽게 우회된다.

## 면접 답변 예시

> Header normalization은 gateway와 downstream이 같은 request를 다르게 해석하지 않도록 신뢰 경계에서 header 규칙을 확정하는 작업입니다. 외부 `Forwarded`와 `X-Forwarded-*`는 제거하거나 신뢰 proxy chain 기준으로 다시 만들고 identity·routing header는 gateway가 생성한 값만 allowlist로 전달하겠습니다. `Content-Length`와 `Transfer-Encoding` 충돌, 병합하면 의미가 달라지는 duplicate header와 잘못된 whitespace는 임의로 고치지 않고 요청을 거부해 request smuggling 여지를 줄입니다. Gateway와 service parser를 함께 거치는 통합 테스트에 중복, casing, comma와 proxy hop 변형을 넣고 audit에는 계산된 client IP와 신뢰 hop을 남깁니다.

## 장점

- IP, protocol, host 기반 보안 판단을 안정화한다.

## 단점

- 중복 header 병합 규칙이 모호하면 request smuggling 위험이 남는다.

## 주의사항 / 실무 팁

- 중복 header와 공백 처리 테스트를 둔다.
