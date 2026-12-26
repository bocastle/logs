# Browser Scheduler와 렌더링 우선순위 정리

## 핵심 요약

- 입력 반응과 부가 작업의 순서를 명확히 한다.
- 긴 microtask chain은 rendering opportunity를 계속 지연시킨다.
- Performance trace에서 input task·microtask·rAF·rendering 순서를 확인한다.

## 개념 설명

Browser Scheduler와 rendering 우선순위는 task·microtask·input·animation frame·style/layout/paint가 main thread 시간을 나눠 쓰는 상황에서 사용자에게 필요한 갱신을 먼저 완료하는 설계다.

event task 후 microtask queue가 비워져야 rendering opportunity로 넘어갈 수 있다. 시각 갱신은 `requestAnimationFrame`, 후순위 task는 `scheduler.postTask`, 무거운 계산은 Worker와 chunking으로 분리한다.

## 예시

```js
scheduler.postTask(updateVisibleState, { priority: "user-visible" });
requestAnimationFrame(() => applyMeasuredLayout());
scheduler.postTask(prefetchDetails, { priority: "background" });
```

보이는 상태 변경, frame에 맞춘 DOM write, 부가 prefetch를 서로 다른 scheduling 경계로 나눈다.

## 면접 답변 예시

> background work가 rendering을 밀어내는 문제를 줄인다. priority API를 써도 동기 long task는 중간에 양보하지 않는다. long task를 먼저 쪼갠 뒤 priority 조정 효과를 측정한다.

## 장점

- frame budget 안에 측정·DOM write·paint를 조정한다.

## 단점

- rAF callback 안의 긴 계산도 frame drop을 만든다.

## 주의사항 / 실무 팁

- DOM read는 모으고 write는 rAF 단계로 나눈다.
