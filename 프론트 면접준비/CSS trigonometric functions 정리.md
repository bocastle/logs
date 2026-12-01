# CSS trigonometric functions 정리

## 핵심 요약

- 원형 메뉴나 시각화 위치를 선언적으로 계산할 수 있다.
- 팀이 수식을 이해하지 못하면 유지보수가 어려워진다.
- 수식이 필요한 컴포넌트에만 제한한다.

## 개념 설명

CSS trigonometric functions는 `sin()`, `cos()`, `tan()` 같은 삼각 함수를 CSS 계산식에 쓰는 기능이다.

원형 배치, 파형, 각도 기반 offset처럼 기하 계산을 CSS custom property와 함께 표현할 수 있다. 일반 spacing 토큰에는 과한 도구일 수 있다.

## 예시

```css
.item {
  --angle: 45deg;
  translate: calc(cos(var(--angle)) * 8rem) calc(sin(var(--angle)) * 8rem);
}
```

`sin()`과 `cos()`로 각도에 따른 원형 위치를 계산하는 예다. `tan()`은 기울기 계산처럼 각도 기반 비율이 필요할 때 쓴다.

## 면접 답변 예시

> CSS trigonometric function은 `sin()`과 `cos()`로 angle을 좌표 성분으로 바꿔 원형 menu나 시각화 위치를 선언적으로 계산하는 기능입니다. Radius와 angle을 custom property로 두면 JavaScript 없이 같은 geometry를 animation할 수 있지만 일반 spacing까지 수식으로 만들지는 않겠습니다. 지원하지 않는 환경에는 겹치지 않는 linear layout을 기본값으로 두고 실제 사용 식을 `@supports` 안에서만 적용합니다. 다양한 item 수와 container 크기에서 overflow, pointer hit area, keyboard 순서와 focus outline이 시각적 위치와 맞는지 검사합니다.

## 장점

- JS 없이 각도 기반 배치를 토큰화할 수 있다.

## 단점

- 브라우저 지원이 부족한 환경에는 fallback이 필요하다.

## 주의사항 / 실무 팁

- `@supports`로 삼각 함수 지원을 확인한다.
