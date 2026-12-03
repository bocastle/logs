# Database Connection Pool Metrics 정리

## 핵심 요약

- pool 포화와 DB query 지연의 상관을 찾는다.
- active 비율만 보면 짧은 spike를 놓친다.
- active·idle·pending·max를 같은 패널에 둔다.

## 개념 설명

connection pool metrics는 pool의 active, idle, pending, creation, timeout 상태를 통해 application과 DB 사이 제한 자원 사용을 보여 주는 지표다.

active가 최대치에 붙고 idle이 0이며 pending이 증가하면 checkout 포화이고, active는 낮은데 create failure가 늘면 network나 인증 문제일 가능성이 크다.

## 예시

```text
pool metrics: active=38 idle=2 pending=17 max=40
checkout p95=420ms timeout=6/min create=1/min
```

사용률 한 점보다 active·idle·pending과 checkout latency의 시간 추세를 요청 QPS, DB CPU와 함께 해석한다.

## 면접 답변 예시

> Connection pool은 제한된 DB connection을 빌려 주는 queue이므로 active 비율만 아니라 idle, pending, checkout latency와 timeout을 같이 봐야 합니다. Active가 max에 붙고 idle이 0인 채 pending이 늘면 pool 포화이고 active는 낮은데 create failure가 늘면 network, 인증이나 DB 수용 문제를 의심하겠습니다. Instance별 max를 모두 합쳐 DB connection budget과 비교하고 query latency, DB CPU와 transaction age를 같은 시간축에 둡니다. Pool 이름과 정규화한 endpoint 정도만 낮은 cardinality label로 사용하고 credential이 든 URL은 metric에 넣지 않습니다.

## 장점

- checkout 대기 증가를 timeout 전에 감지한다.

## 단점

- metric label에 connection URL을 그대로 넣으면 credential이 노출될 수 있다.

## 주의사항 / 실무 팁

- checkout p95와 timeout rate를 함께 알림화한다.
