# CSS @supports 정리

## 핵심 요약

- 점진적 향상을 CSS 안에 명확히 남길 수 있다.
- 조건이 실제 필요한 선언과 다르면 잘못된 브라우저에 향상 스타일이 들어간다.
- 기본 스타일을 먼저 작성하고 `@supports`를 덧붙인다.

## 개념 설명

CSS `@supports`는 브라우저가 특정 CSS 선언이나 selector를 지원하는지 검사해 스타일을 분기하는 feature query다.

기본 fallback 스타일을 먼저 쓰고, `@supports` 안에서 container query, anchor positioning, newer selector 같은 향상 스타일을 덮는다.

## 예시

```css
.card { display: block; }
@supports (container-type: inline-size) {
  .card { container-type: inline-size; }
}
```

`@supports` feature query로 지원 브라우저에만 새 레이아웃 기능을 켜고, 바깥에는 fallback을 남긴다.

## 면접 답변 예시

> CSS `@supports`는 browser가 특정 property-value 조합이나 selector 문법을 이해하는지 확인해 progressive enhancement를 적용하는 feature query입니다. 먼저 읽고 조작할 수 있는 fallback을 만든 뒤 실제 사용할 핵심 선언과 같은 조건 안에서만 새 layout을 덮겠습니다. 조건이 true라는 것은 문법을 parse한다는 뜻이지 모든 edge case가 버그 없이 동작한다는 보장은 아니므로 실제 component 행동도 테스트합니다. 지원·미지원과 부분 지원 환경의 screenshot, keyboard 흐름과 content 노출을 함께 회귀 자료로 남깁니다.

## 장점

- 브라우저 지원 차이를 런타임 조건으로 흡수한다.

## 단점

- `@supports selector()` 지원도 브라우저별로 확인해야 한다.

## 주의사항 / 실무 팁

- 조건에는 실제 사용할 핵심 선언을 넣는다.
