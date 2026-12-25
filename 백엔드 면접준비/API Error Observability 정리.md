# API Error Observability 정리

## 핵심 요약

- 장애 탐지와 고객 문의 추적이 빨라진다.
- 민감정보를 오류 로그에 넣으면 관측성이 보안 사고가 된다.
- metric label은 route template과 error_code 중심으로 제한한다.

## 개념 설명

API Error Observability는 API 오류를 상태 코드, 오류 코드, trace id, route, client id 기준으로 관측 가능하게 남기는 설계다.

응답에는 request id를 내려주고 로그와 metric에는 같은 id, `error_code`, latency, upstream 원인을 구조화해 기록한다.

## 예시

```text
metric api_errors_total{route="/orders",status="503",error_code="UPSTREAM_TIMEOUT"}
log request_id=req_7 trace_id=abc error_code=UPSTREAM_TIMEOUT
```

metric과 로그가 같은 `error_code`를 쓰면 급증한 오류에서 원본 요청까지 빠르게 좁힐 수 있다.

## 면접 답변 예시

> API error observability는 client 입력, domain 거부, dependency와 server bug를 안정적인 error code로 분류하고 metric·log·trace를 같은 request ID로 연결하는 설계입니다. Metric label은 route template, status와 낮은 cardinality code로 제한하고 user ID나 원본 URL은 trace·보호된 log에서만 조회하겠습니다. Response에는 문의 가능한 request ID를 주되 stack, token, request body와 개인정보는 노출하거나 무차별 기록하지 않습니다. 5xx·보안 오류는 보존하고 반복 4xx는 정책에 따라 sampling하며 error rate, latency와 affected request를 SLO·배포 기준으로 비교합니다.

## 장점

- 오류 코드별 SLO와 알림을 만들 수 있다.

## 단점

- cardinality 높은 필드를 metric label로 쓰면 비용이 폭증한다.

## 주의사항 / 실무 팁

- 응답의 request id를 로그·trace와 같은 값으로 맞춘다.
