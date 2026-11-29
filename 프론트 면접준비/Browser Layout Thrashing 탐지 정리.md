# Browser Layout Thrashing 탐지 정리

## 핵심 요약

- 반복 강제 reflow를 줄여 frame time을 낮춘다.
- rAF에 넣기만 하고 그 안에서 read/write를 교차하면 thrashing이 남는다.
- Performance 패널의 forced reflow warning과 call stack을 본다.

## 개념 설명

Layout thrashing은 JavaScript가 DOM/style write와 `offsetWidth`·`getBoundingClientRect()` 같은 layout read를 반복 교차해 브라우저가 강제 동기 layout을 여러 번 실행하는 성능 문제다.

style invalidation 후 geometry API를 읽으면 정확한 값을 위해 layout을 즉시 수행할 수 있다. Performance trace의 forced reflow·layout event와 call stack을 보고 read를 먼저 모은 뒤 write를 batch한다.

## 예시

```js
const width = container.getBoundingClientRect().width;
const widths = items.map(() => width);
requestAnimationFrame(() => {
  items.forEach((item, index) => item.style.width = `${widths[index]}px`);
});
```

container geometry를 한 번 읽고 모든 item write를 다음 animation frame에 모아 read/write 교차를 끊는다.

## 면접 답변 예시

> interaction 중 느린 코드의 정확한 call stack을 찾는다. layout 횟수보다 하나의 큰 layout 비용이 문제일 수도 있다. CSS layout·container query로 JS 측정을 제거할 수 있는지 먼저 검토한다.

## 장점

- layout read/write 책임을 함수 단계로 나눈다.

## 단점

- 캐시한 geometry가 resize·font load 후 오래될 수 있다.

## 주의사항 / 실무 팁

- measurement phase와 mutation phase를 별도 queue로 나눈다.
