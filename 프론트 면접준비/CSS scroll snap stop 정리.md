# CSS scroll snap stop 정리

## 핵심 요약

- 단계별 스크롤 컨텐츠의 중간 항목 누락을 줄인다.
- every item에 `always`를 쓰면 긴 목록 탐색이 답답해진다.
- 건너뛰면 안 되는 핵심 step에만 `always`를 쓴다.

## 개념 설명

CSS `scroll-snap-stop`은 scroll snap container의 스크롤 동작이 가능한 snap position을 지나칠 때 그 위치에 반드시 멈출지 정하는 snap item 속성이다.

container에 `scroll-snap-type`이 있고 item에 `scroll-snap-align`이 있어야 snap position이 생긴다. `scroll-snap-stop: always`는 빠른 스크롤이 해당 position을 건너뛰지 못하게 한다.

## 예시

```css
.carousel { scroll-snap-type: inline mandatory; overflow-x: auto; }
.slide { scroll-snap-align: start; scroll-snap-stop: always; }
```

carousel의 각 slide를 mandatory snap position으로 만들고 빠른 swipe에서도 중간 slide를 건너뛰지 않게 한다.

## 면접 답변 예시

> `scroll-snap-stop`은 빠른 swipe나 scroll이 특정 snap position을 건너뛸 수 있는지를 item별로 제어합니다. Container의 `scroll-snap-type`과 item의 `scroll-snap-align`이 먼저 있어야 하며 `always`는 결제 step처럼 반드시 거쳐야 하는 위치에만 제한하겠습니다. 모든 card에 mandatory와 always를 쓰면 긴 content의 중간을 보기 어렵고 trackpad 탐색이 답답해질 수 있습니다. Touch, mouse wheel, trackpad, keyboard와 programmatic focus 이동을 테스트하고 reduced motion 환경에는 smooth scroll을 강제하지 않습니다.

## 장점

- carousel·stepper의 현재 위치를 안정적으로 만든다.

## 단점

- mandatory snap은 컨텐츠가 viewport보다 큰 경우 중간을 보기 어렵게 할 수 있다.

## 주의사항 / 실무 팁

- touch·trackpad·keyboard·programmatic scroll을 별도 테스트한다.
