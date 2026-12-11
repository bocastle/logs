# CSS environment variable safe-area 정리

## 핵심 요약

- 노치와 홈 인디케이터가 있는 기기에서 주요 버튼을 보호한다.
- safe-area 값을 빼먹으면 하단 CTA가 OS UI에 가릴 수 있다.
- 하단, 상단 fixed 영역마다 필요한 inset만 적용한다.

## 개념 설명

CSS safe-area environment variable은 노치, 둥근 모서리, 홈 인디케이터처럼 OS UI가 가리는 영역을 CSS에서 참조하는 값이다.

`env(safe-area-inset-bottom)` 같은 값을 fixed footer의 `padding`에 더해 버튼이 물리 화면 가장자리 UI에 가리지 않게 한다.

## 예시

```css
.bottom-bar {
  padding-block-end: max(1rem, env(safe-area-inset-bottom));
}
```

`env()`와 `safe-area-inset-bottom`을 하단 `padding`에 반영해 모바일 고정 바가 홈 인디케이터와 겹치지 않게 한다.

## 면접 답변 예시

> Safe-area environment variable은 notch, 둥근 모서리와 home indicator가 content를 가리지 않도록 browser가 제공하는 inset입니다. `viewport-fit=cover`를 사용하는 화면의 fixed header·footer에서 필요한 방향에만 `env(safe-area-inset-*)`를 padding이나 위치 계산에 반영하겠습니다. 기본 여백을 더할지 `max()`로 최소값을 보장할지 design 의도를 정하지 않고 여러 wrapper에서 중복 적용하면 특정 기기에서 공간이 과해집니다. Portrait·landscape, 설치형 web app과 browser UI 상태를 실제 기기나 simulator에서 바꿔 CTA, focus ring과 scroll 끝이 가려지지 않는지 확인합니다.

## 장점

- 모바일 fixed UI의 여백 기준을 플랫폼 값과 연결한다.

## 단점

- 모든 브라우저와 디바이스에서 값이 같은 방식으로 나오지는 않는다.

## 주의사항 / 실무 팁

- 실기기나 시뮬레이터에서 노치 방향 전환을 확인한다.
