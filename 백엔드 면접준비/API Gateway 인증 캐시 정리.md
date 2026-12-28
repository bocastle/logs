# API Gateway 인증 캐시 정리

## 핵심 요약

- 인증 서버 부하와 API p95 지연을 줄인다.
- 폐기된 토큰이 TTL 동안 계속 허용될 수 있다.
- 고위험 scope는 더 짧은 TTL이나 캐시 우회를 쓴다.

## 개념 설명

API Gateway 인증 캐시는 token introspection이나 권한 조회 결과를 짧게 저장해 인증 경로 지연을 줄이는 기법이다.

캐시 키는 token hash, issuer, audience, scope를 포함하고 TTL은 토큰 만료와 폐기 전파 요구보다 짧게 둔다.

## 예시

```text
key = authz:{sha256(token)}:{audience}
ttl = min(token_exp-now, 60s)
cache value = subject, scopes, tenant
```

토큰 원문 대신 hash를 키로 써야 gateway 저장소나 로그에서 bearer token이 노출되지 않는다.

## 면접 답변 예시

> Gateway 인증 캐시는 token introspection이나 공통 policy 결과를 짧게 재사용해 인증 서버 부하와 latency를 줄이는 방법입니다. Token 원문은 저장하지 않고 hash, issuer와 audience로 key를 만들며 value에는 검증 시각, subject, tenant, scope와 실제 expiry를 포함하겠습니다. Cache TTL은 token 만료보다 짧고 revocation 전파 SLA에 맞추며 고위험 scope는 더 짧게 두거나 cache를 우회합니다. Hit ratio만 최적화하지 않고 폐기된 token이 차단되기까지 걸린 시간, stale allow와 introspection 장애 때 fail-open 여부를 보안 테스트합니다.

## 장점

- 일시적인 introspection 지연을 완화할 수 있다.

## 단점

- token 원문을 캐시 키나 로그에 남기면 탈취 위험이 생긴다.

## 주의사항 / 실무 팁

- token hash만 저장하고 원문은 남기지 않는다.
