# Browser Image Priority 정리

## 핵심 요약

- LCP image의 queue 대기를 줄인다.
- LCP image에 lazy loading을 쓰면 발견과 요청이 늦어진다.
- LCP candidate와 실제 LCP element가 일치하는지 확인한다.

## 개념 설명

Browser Image Priority는 이미지의 마크업 발견 시점, viewport 가까움, lazy loading, `fetchpriority`, preload 힌트를 종합해 브라우저가 image request 순서를 조정하는 결과다.

LCP image는 initial HTML에 `<img>`로 두고 `loading="eager"` 기본 행동과 `fetchpriority="high"`를 활용한다. fold 아래 image는 `loading="lazy"`로 네트워크 경쟁에서 늦춘다.

## 예시

```html
<img src="/hero.avif" fetchpriority="high" width="1280" height="720" alt="제품 주요 화면" />
<img src="/related.avif" loading="lazy" decoding="async" alt="관련 기능 화면" />
```

첫 화면 hero는 우선 요청하고 관련 콘텐츠 image는 viewport에 가까워질 때 로드한다.

## 면접 답변 예시

> Image priority는 browser가 발견 시점, viewport 거리, lazy loading과 `fetchpriority` hint를 종합해 요청 순서를 정하는 결과입니다. LCP 후보는 initial HTML의 실제 `<img>`로 발견되게 하고 lazy loading을 빼며 필요한 한두 장만 high priority로 표시하겠습니다. 숨겨진 carousel image를 모두 eager로 두면 핵심 CSS와 image끼리 bandwidth를 다투므로 fold 아래 자산은 lazy load합니다. 실제 LCP element, request start와 priority를 Network·Performance에서 확인하고 `width`, `height`, `srcset`과 `sizes`가 올바른 candidate를 고르는지도 함께 검증합니다.

## 장점

- fold 아래 image가 초기 bandwidth를 차지하는 것을 줄인다.

## 단점

- 너무 많은 high image는 서로 경쟁한다.

## 주의사항 / 실무 팁

- priority·initiator·start time을 Network 패널에서 본다.
