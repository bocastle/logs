# CSS view-transition-name 설계 정리

## 핵심 요약

- 화면 전환의 시각적 연속성을 높인다.
- 중복 이름은 transition 충돌을 만든다.
- 반복 목록은 고유 id 기반 이름을 쓴다.

## 개념 설명

View Transition 이름 설계는 페이지 전환에서 어떤 요소가 이전 화면과 다음 화면 사이에 이어지는지 CSS 이름으로 연결하는 작업이다.

`view-transition-name`은 같은 이름끼리 snapshot을 연결한다. 목록의 여러 항목에 같은 이름을 주면 충돌하므로 id 기반으로 고유하게 만들어야 한다.

## 예시

```css
.product-card[data-id="42"] { view-transition-name: product-42; }
```

상품 카드에서 상세 화면으로 이동할 때 같은 상품만 전환되도록 고유 이름을 준다.

## 면접 답변 예시

> `view-transition-name`은 이전·다음 화면의 snapshot에서 같은 이름을 가진 element를 공유 요소로 연결하는 식별자입니다. 반복 목록에는 item ID 기반의 고유 이름을 주고 같은 snapshot 안에서 중복되지 않게 하며 사라진 item에는 이름을 남기지 않겠습니다. 큰 page 전체보다 의미 있는 image나 title부터 적용해 snapshot memory와 compositing 비용을 제한합니다. 지원하지 않는 환경에서도 navigation이 정상 동작하게 하고 `prefers-reduced-motion`에서는 전환을 제거하거나 단순 fade로 줄인 뒤 route 취소와 빠른 연속 탐색도 테스트합니다.

## 장점

- 공유 요소 전환을 JS 애니메이션보다 단순하게 만들 수 있다.

## 단점

- 큰 snapshot은 메모리와 합성 비용을 키운다.

## 주의사항 / 실무 팁

- 큰 영역보다 의미 있는 작은 요소부터 적용한다.
