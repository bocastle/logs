# CSS relative color syntax 정리

## 핵심 요약

- 기준 token과 파생 색의 관계가 CSS에 남는다.
- channel 범위를 과도하게 바꾸면 gamut clipping이 생길 수 있다.
- 기준 color와 최종 목표 color space를 같게 맞춘다.

## 개념 설명

CSS relative color syntax는 기준 color의 channel을 이름으로 참조해 밝기·크로마·alpha 등을 변형한 새 color를 만드는 문법이다.

`oklch(from var(--brand) calc(l + .12) c h / .8)`처럼 `from` 뒤 origin color을 지정하고 해당 color function의 channel 값을 계산한다.

## 예시

```css
.button:hover {
  background: oklch(from var(--brand) calc(l - 0.08) c h);
}
```

brand의 chroma와 hue는 유지하고 lightness만 낮춰 hover variant를 만든다.

## 면접 답변 예시

> CSS relative color syntax는 기준 color를 `from`으로 받아 같은 color function의 channel을 계산해 상태 색을 파생하는 문법입니다. 예를 들어 OKLCH에서 lightness만 낮추고 chroma와 hue를 유지하면 brand token이 바뀌어도 hover 관계를 함께 갱신할 수 있습니다. 다만 계산식이 contrast나 gamut을 자동 보장하지 않으므로 light·dark theme와 disabled·hover 조합을 실제 최종 색으로 검사하겠습니다. 미지원 환경에는 명시적 fallback token을 먼저 선언하고 channel 이름과 color space가 다른 함수 사이에서 같은 의미라고 가정하지 않습니다.

## 장점

- 테마 token이 바뀌어도 상태 color가 함께 갱신된다.

## 단점

- 서로 다른 color space의 channel 의미를 혼동하기 쉽다.

## 주의사항 / 실무 팁

- 계산 후 gamut과 contrast를 확인한다.
