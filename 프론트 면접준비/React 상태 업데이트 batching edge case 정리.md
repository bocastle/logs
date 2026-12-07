# React 상태 업데이트 batching edge case 정리

## 핵심 요약

- React 18 자동 batching은 Promise와 timeout callback의 여러 state 변경도 한 commit으로 합쳐 렌더 수를 줄인다.
- setState 직후 DOM을 읽으면 batching 때문에 아직 이전 layout이어서 잘못된 위치를 측정할 수 있다.
- 이전 값에 의존하는 변경은 updater 함수로 작성해 automatic batching 유무와 관계없이 최종 값을 보존한다.

## 개념 설명

React 상태 업데이트 batching은 여러 setState를 한 번의 렌더로 묶지만 외부 이벤트나 flushSync 같은 예외를 이해해야 한다.

React 18 이후 비동기 콜백도 자동 배치되지만 DOM을 즉시 읽어야 하는 특수 상황에서는 flushSync가 렌더 경계를 앞당긴다.

## 예시

```tsx
flushSync(() => setOpen(true));
dialogRef.current?.focus();
```

포커스를 즉시 옮겨야 할 때만 동기 commit을 강제하고 남용하면 반응성이 떨어진다.

## 면접 답변 예시

> flushSync는 포커스 이동 전 DOM이 꼭 존재해야 하는 제한된 integration에서 commit 시점을 명시한다. legacy root와 createRoot의 배치 차이를 섞어 테스트하면 production 환경과 다른 render 횟수를 기대하게 된다. createRoot 기반 테스트에서 event, Promise, timeout 각각의 commit 수와 DOM 관찰 시점을 확인한다.

## 장점

- functional updater를 쓰면 배치 경계가 달라져도 각 요청이 최신 큐 state를 기준으로 계산된다.

## 단점

- flushSync를 자주 호출하면 concurrent scheduling을 막고 관련 없는 pending update까지 동기 처리할 수 있다.

## 주의사항 / 실무 팁

- 외부 imperative API가 즉시 DOM을 요구하는 한 줄만 flushSync로 감싸고 비싼 계산은 경계 밖에 둔다.
