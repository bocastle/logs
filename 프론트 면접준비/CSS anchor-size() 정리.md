# CSS anchor-size() 정리

## 핵심 요약

- trigger 크기를 재는 JS를 줄인다.
- anchor 연결이 없으면 값 해석이 실패할 수 있다.
- fallback 길이를 함께 제공한다.

## 개념 설명

CSS `anchor-size()`는 anchor positioning 관계의 기준 요소가 가진 width·height·inline·block 크기를 positioned element의 CSS 값에서 참조하는 함수다.

`position-anchor`로 기본 anchor를 지정한 뒤 `inline-size: anchor-size(width)`로 popover 폭을 trigger에 맞춘다. 선택 anchor가 없을 때의 fallback 값도 정한다.

## 예시

```css
.trigger { anchor-name: --field; }
.suggestions {
  position-anchor: --field;
  inline-size: anchor-size(width, 18rem);
}
```

자동완성 목록의 inline size를 입력 필드 width에 맞추고 anchor 해석 실패 시 18rem을 쓴다.

## 면접 답변 예시

> `anchor-size()`는 positioned element가 연결된 anchor의 width·height 또는 logical size를 CSS 계산에 참조하는 함수입니다. Autocomplete panel을 input 폭에 맞출 때 DOM 측정 listener를 줄일 수 있지만 anchor 연결 실패와 미지원 환경을 위해 함수 안 fallback과 기본 layout을 함께 두겠습니다. 같은 폭을 그대로 쓰면 작은 viewport를 넘을 수 있어 `max-inline-size`와 available space 제약을 같이 적용합니다. Anchor resize, writing mode, zoom과 viewport 경계에서 panel 크기, focus와 hit area가 올바른지 실제 browser로 테스트합니다.

## 장점

- 입력 폭 변경에 floating panel이 즉시 따라간다.

## 단점

- min/max 제약 없이 같은 폭을 쓰면 작은 viewport를 넘을 수 있다.

## 주의사항 / 실무 팁

- `max-inline-size` 또는 viewport 제약으로 과대 크기를 막는다.
