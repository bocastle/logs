# API Circuit Breaker Metrics 정리

## 핵심 요약

- 장애 전파 차단이 실제로 동작했는지 확인할 수 있다.
- label cardinality가 높으면 metric 비용이 커진다.
- dependency와 route template 정도로 label을 제한한다.

## 개념 설명

API Circuit Breaker Metrics는 회로 상태와 전이, 차단 요청 수, fallback 결과를 운영자가 볼 수 있게 만든 지표다.

closed/open/half-open 상태, state transition count, rejected calls, slow calls, fallback success를 dependency와 route label로 기록한다.

## 예시

```text
circuit_state{name="payment"} 1
circuit_rejected_total{name="payment",route="/checkout"} 42
circuit_transition_total{from="half_open",to="open"} 3
```

전이 지표가 있어야 회로가 자주 흔들리는지, 계속 open인지, half-open에서 실패하는지 구분할 수 있다.

## 면접 답변 예시

> Circuit breaker metric은 dependency별 closed, open, half-open 상태뿐 아니라 왜 전이했고 사용자 요청이 얼마나 차단됐는지 보여줘야 합니다. Failure·slow-call 비율, open duration, rejected call과 half-open probe 결과를 route template 정도의 낮은 cardinality label로 기록하겠습니다. Fallback이 응답을 만들었더라도 정상 dependency 성공과 섞지 않고 stale·degraded 같은 별도 result와 business 영향으로 집계합니다. Open과 close가 반복되는 flapping, 장시간 open과 rejected 증가에 경보를 두고 timeout·retry metric과 같은 dashboard에서 임계값을 조정합니다.

## 장점

- fallback 품질과 사용자 영향을 함께 볼 수 있다.

## 단점

- state만 보고 rejected count를 놓치면 사용자 영향이 가려진다.

## 주의사항 / 실무 팁

- open duration과 rejected count를 알림에 포함한다.
