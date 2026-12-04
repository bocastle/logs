# CSS light-dark() 정리

## 핵심 요약

- 테마 선택자 중복을 줄인다.
- `color-scheme`을 허용하지 않으면 예상한 분기가 일어나지 않을 수 있다.
- `:root`나 컴포넌트의 `color-scheme`을 먼저 설정한다.

## 개념 설명

CSS `light-dark()`는 요소의 사용 color scheme에 따라 light용 첫 번째 color 또는 dark용 두 번째 color를 선택하는 CSS 함수다.

상위 영역에 `color-scheme: light dark`를 허용한 뒤 `light-dark(lightColor, darkColor)`를 쓴다. 활성 scheme이 하나뿐이면 그 scheme의 color만 선택된다.

## 예시

```css
:root { color-scheme: light dark; }
.panel {
  color: light-dark(#20242b, #f3f5f7);
  background: light-dark(#fff, #16191f);
}
```

하나의 선언에 light·dark 텍스트와 배경 색을 함께 적어 현재 color scheme에 맞게 고른다.

## 면접 답변 예시

> `light-dark()`는 element에 사용되는 color scheme에 따라 첫 번째 light color나 두 번째 dark color를 선택하는 함수입니다. 먼저 `color-scheme: light dark`로 두 scheme을 허용하고 semantic token의 표현값에 사용해 component마다 theme selector를 반복하지 않겠습니다. Text와 background 조합은 light·dark 각각 contrast를 검사하고 nested component가 다른 `color-scheme`을 가질 때도 결과를 확인합니다. 미지원 환경에는 앞선 fallback 선언을 두며 forced-colors에서는 사용자 색을 방해하려고 값을 강제하지 않습니다.

## 장점

- 컴포넌트 token에 light·dark 쌍을 직접 남긴다.

## 단점

- 색 쌍이 많아지면 semantic token 구조가 더 적합할 수 있다.

## 주의사항 / 실무 팁

- semantic color token의 표현 방식으로 제한한다.
