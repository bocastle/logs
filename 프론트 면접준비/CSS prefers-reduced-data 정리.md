# CSS prefers-reduced-data 정리

## 핵심 요약

- 데이터 절약 사용자의 네트워크 비용을 줄인다.
- 브라우저 지원이 제한적이라 기본 최적화를 대체할 수 없다.
- 장식성 큰 asset부터 줄인다.

## 개념 설명

`prefers-reduced-data`는 사용자가 데이터 사용량 절감을 선호하는지 CSS media query로 확인하는 조건이다.

`@media (prefers-reduced-data: reduce)`에서 큰 배경 이미지, 자동 로드 장식, 고해상도 asset을 줄여 네트워크 부담을 낮출 수 있다.

## 예시

```css
.hero { background-image: url("/hero-large.avif"); }
@media (prefers-reduced-data: reduce) {
  .hero { background-image: url("/hero-small.avif"); }
  .decorative-media { display: none; }
}
```

`prefers-reduced-data: reduce` 사용자를 위해 핵심 이미지는 저용량으로 바꾸고 장식 media는 제외하는 예다.

## 면접 답변 예시

> `prefers-reduced-data`는 사용자가 data 사용량 절감을 원한다는 preference를 CSS에서 확인하는 Media Queries Level 5 기능입니다. 아직 지원 차이가 있으므로 기본 asset부터 충분히 최적화하고 이 query는 큰 장식 배경을 줄이거나 저용량 대체를 고르는 enhancement로 사용하겠습니다. JavaScript가 media query 확인 전에 fetch를 시작하면 CSS만으로 막을 수 없으므로 `matchMedia`, 사용자 설정이나 가능한 환경의 Save-Data 신호를 resource 선택 전에 반영합니다. 핵심 정보 이미지는 없애지 않고 저용량 대안을 제공하며 reduce·미지원 환경의 요청 수, 전송 byte와 화면 완성도를 측정합니다.

## 장점

- 핵심 정보와 장식 리소스를 구분하게 만든다.

## 단점

- 이미지를 제거하면 정보 전달이 빠질 수 있다.

## 주의사항 / 실무 팁

- 콘텐츠 의미가 있는 이미지는 저용량 대체를 둔다.
