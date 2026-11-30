# Web Performance RUM 정리

## 핵심 요약

- 실제 기기와 네트워크의 성능 분포를 본다.
- 전수 이벤트 전송은 네트워크와 분석 비용을 키운다.
- 지표별 sampling과 privacy 정규화 규칙을 정한다.

## 개념 설명

Web Performance RUM은 실제 사용자의 기기·네트워크·route·interaction에서 발생한 LCP·INP 등 로딩과 반응성 지표를 수집해 분포로 분석하는 관측 방식이다.

`PerformanceObserver`로 LCP, layout shift, event, navigation, resource entry를 받고 route·release·device class·connection context와 함께 sampling해 beacon으로 전송한다.

## 예시

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) queueMetric(entry);
});
observer.observe({ type: "largest-contentful-paint", buffered: true });
```

이미 발생한 LCP entry도 `buffered` 관찰로 받아 release와 route context에 연결한다.

## 면접 답변 예시

> Web Performance RUM은 실제 사용자의 device, network와 interaction에서 LCP·INP·CLS 같은 성능 분포를 수집하는 방식입니다. 평균만 보지 않고 route·release·device class별 p75와 p95를 sample count와 함께 보고 회귀가 큰 집단을 lab에서 재현하겠습니다. SPA route 전환을 문서 navigation과 같은 기준으로 섞지 않고 lifecycle과 metric 정의를 별도로 두며 release와 정규화된 route ID를 남깁니다. URL query, selector와 resource 이름에서 개인정보를 제거하고 sampling, 전송 실패와 browser 지원 차이로 생기는 표본 편향도 dashboard에 표시합니다.

## 장점

- release·route·segment별 회귀를 찾는다.

## 단점

- resource URL과 selector에 개인정보가 섞일 수 있다.

## 주의사항 / 실무 팁

- p75·p95와 sample count를 함께 본다.
