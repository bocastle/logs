# CSS masonry layout 정리

## 핵심 요약

- 서로 다른 높이의 card를 빈 공간 적게 배치한다.
- experimental 문법과 브라우저 지원이 변할 수 있다.
- DOM source order를 의미 순서로 먼저 고정한다.

## 개념 설명

CSS masonry layout은 한 축은 엄격한 grid track을 사용하고 다른 축은 앞선 항목 중 공간이 가장 많이 남은 lane에 다음 항목을 놓는 waterfall 레이아웃이다.

CSS Grid Level 3의 grid-lanes model은 `display: grid-lanes`와 grid track을 함께 사용한다. visual placement와 DOM source order·sequential focus order가 달라 보일 수 있으므로 지원과 접근성을 확인한다.

## 예시

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(14rem, 1fr));
}
@supports (display: grid-lanes) {
  .gallery { display: grid-lanes; }
}
```

미지원 환경에서는 일반 grid로 순서를 유지하고 지원 환경에서만 grid-lanes waterfall 배치를 적용한다.

## 면접 답변 예시

> CSS masonry, 즉 grid lanes는 높이가 다른 item을 현재 가장 짧은 lane에 배치하는 1축 grid layout입니다. 현재 Working Draft의 `display: grid-lanes` 문법은 변경될 수 있으므로 기본은 source order를 보존하는 일반 grid로 만들고 지원 환경에서만 enhancement하겠습니다. Image의 width·height를 미리 제공해 load 중 lane 재배치를 줄이고 spanning item이 시각 순서를 크게 뒤섞지 않는지 확인합니다. Keyboard focus와 screen reader는 DOM 순서를 따르므로 시각적 backtracking, 처음부터 끝까지의 읽기 순서와 fallback을 함께 테스트합니다.

## 장점

- JS로 column을 나누는 배치 로직을 줄일 수 있다.

## 단점

- 시각 순서와 DOM 읽기·Tab 순서가 달라 혼란을 줄 수 있다.

## 주의사항 / 실무 팁

- `@supports`와 일반 grid fallback을 둔다.
