# CSS animation-composition 정리

## 핵심 요약

- 여러 모션 효과를 한 속성에서 조합하기 쉬워진다.
- 지원하지 않는 브라우저에서는 합성 결과가 달라질 수 있다.
- `replace`와 `add` 결과를 작은 예제로 먼저 검증한다.

## 개념 설명

`animation-composition`은 여러 애니메이션이 같은 속성에 적용될 때 값을 replace, add, accumulate 중 어떻게 합성할지 정하는 CSS 속성이다.

기본값은 `replace`이고, `add`와 `accumulate`는 속성별 합성 규칙에 따라 underlying value와 animation effect를 조합한다.

## 예시

```css
.badge {
  animation: pulse 600ms infinite, nudge 600ms infinite;
  animation-composition: replace, add;
}
```

`animation-composition: replace, add`로 하나는 값을 대체하고 다른 하나는 기존 효과에 더하는 예다.

## 면접 답변 예시

> `animation-composition`은 여러 animation이 같은 property에 기여할 때 effect를 `replace`, `add`나 `accumulate`로 합성하는 규칙입니다. 값이 단순 숫자 덧셈처럼 동작한다고 가정하지 않고 transform 등 대상 property의 합성 결과를 작은 fixture로 확인하겠습니다. 지원하지 않는 환경에는 한 animation만 남아도 의미가 유지되는 fallback을 두고 같은 property를 건드리는 이름과 composition 목록을 가까이 관리합니다. `prefers-reduced-motion`에서는 합성 motion을 줄이며 frame time, 최종 위치와 focus hit area를 실제 browser에서 검증합니다.

## 장점

- JS로 애니메이션 값을 합치는 코드를 줄일 수 있다.

## 단점

- add와 accumulate 의미를 팀이 이해하지 못하면 모션 회귀가 생긴다.

## 주의사항 / 실무 팁

- `@supports`와 `prefers-reduced-motion` fallback을 둔다.
