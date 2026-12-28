# Browser BFCache NotRestoredReasons 정리

## 핵심 요약

- bfcache miss를 추측 대신 reason code로 좁힌다.
- 브라우저 지원과 reason code 범위가 다를 수 있다.
- `PerformanceNavigationTiming.type`과 `pageshow.persisted`를 함께 기록한다.

## 개념 설명

BFCache NotRestoredReasons는 back/forward navigation에서 이전 page가 bfcache로 복원되지 못한 이유를 `PerformanceNavigationTiming.notRestoredReasons`로 조사하는 진단 데이터다.

navigation entry의 `notRestoredReasons` tree는 top document와 same-origin child frame의 `reasons`/`children`을 포함할 수 있다. reason code와 page lifecycle listener·resource 상태를 연결해 차단 원인을 좁힌다.

## 예시

```js
const nav = performance.getEntriesByType("navigation")[0];
if (nav.type === "back_forward") {
  console.log(nav.notRestoredReasons?.reasons, nav.notRestoredReasons?.children);
}
```

back_forward navigation이 불완전 복원된 경우 reason tree를 남겨 unload listener·frame·resource 문제를 조사한다.

## 면접 답변 예시

> release 전후 bfcache 회귀를 정량화한다. notRestoredReasons가 없다고 bfcache hit인 것은 아니므로 navigation type과 `pageshow.persisted`를 함께 봐야 한다. unload listener 제거 등 수정 후 실제 back/forward 복원을 다시 검증한다.

## 장점

- iframe이 포함된 page의 차단 위치를 tree로 파악한다.

## 단점

- cross-origin frame의 상세 이유는 privacy 때문에 제한될 수 있다.

## 주의사항 / 실무 팁

- reason code를 route·release·browser version별로 집계한다.
