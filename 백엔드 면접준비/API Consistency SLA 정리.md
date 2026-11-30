# API Consistency SLA 정리

## 핵심 요약

- 호출자가 stale read 가능성을 예측할 수 있다.
- 문서화되지 않은 지연은 데이터 유실처럼 보인다.
- API별 read-your-writes 필요 여부를 나눈다.

## 개념 설명

API Consistency SLA는 쓰기 후 읽기, 복제 지연, 캐시 반영 지연을 호출자에게 어느 수준까지 보장할지 정하는 약속이다.

강한 일관성이 필요한 경로는 primary read나 session token을 쓰고, eventual 경로는 최대 지연과 보상 UX를 문서화한다.

## 예시

```text
POST /orders -> 201 + consistency_token
GET /orders/{id} with token -> primary read
list endpoint -> eventual, max_lag=5s
```

`consistency_token`이 있으면 특정 사용자 흐름만 강하게 보장하고 목록 API는 비용 낮은 eventual read로 둘 수 있다.

## 면접 답변 예시

> API consistency SLA는 write가 성공한 뒤 어떤 read에서 언제부터 그 결과를 볼 수 있는지 명시하는 약속입니다. 주문 상세처럼 read-your-writes가 필요한 흐름은 primary read나 consistency token을 사용하고 목록은 `99%가 5초 안에 반영`처럼 허용 지연과 측정 기준을 문서화하겠습니다. Commit 시각부터 client가 사용하는 read path에서 expected version이 관측될 때까지를 측정해 replica와 cache lag를 같은 SLO에 연결합니다. SLA를 넘으면 pending 안내와 idempotent 재시도·조회 경로를 제공하고 위반률을 status와 장애 공지에도 반영합니다.

## 장점

- 비싼 강한 일관성을 필요한 API에만 적용할 수 있다.

## 단점

- 모든 읽기를 primary로 보내면 확장성이 떨어진다.

## 주의사항 / 실무 팁

- 복제 지연 지표와 사용자 오류를 함께 본다.
