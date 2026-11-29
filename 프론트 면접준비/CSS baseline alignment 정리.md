# CSS baseline alignment 정리

## 핵심 요약

- 폰트 크기가 다른 텍스트의 읽기 선을 맞춘다.
- fallback font metric이 바뀌면 baseline 위치도 바뀐다.
- 중심 정렬보다 텍스트 읽기 선이 중요한 UI에 쓴다.

## 개념 설명

CSS baseline alignment는 flex·grid·inline alignment context에서 서로 다른 크기의 텍스트와 컨트롤 박스를 first 또는 last baseline set에 맞추는 정렬 방식이다.

`align-items: first baseline`은 항목의 첫 baseline-sharing group을, `last baseline`은 마지막 baseline을 정렬한다. 공유 baseline이 없으면 정의된 fallback alignment를 사용한다.

## 예시

```css
.price-row {
  display: flex;
  align-items: first baseline;
  gap: .5rem;
}
```

큰 가격과 작은 통화·기간 label의 첫 텍스트 baseline을 맞춰 숫자가 자연스럽게 읽히게 한다.

## 면접 답변 예시

> Baseline alignment는 박스 중심이 아니라 글자가 놓이는 읽기 선을 맞춰 font 크기가 다른 가격, 단위와 label을 자연스럽게 정렬하는 방식입니다. Flex나 grid에서 `first baseline`은 첫 줄, `last baseline`은 마지막 줄의 baseline-sharing group을 기준으로 한다는 차이를 명시하겠습니다. Baseline이 없는 image나 일부 control은 synthesized baseline과 fallback alignment를 사용해 예상과 다를 수 있습니다. Webfont 로딩 전후, 여러 줄 text, input·button, RTL과 vertical writing에서 실제 font metric으로 정렬을 회귀 테스트합니다.

## 장점

- icon·input·label의 세로 정렬을 의미 있는 기준에 맞춘다.

## 단점

- baseline이 없는 요소는 synthesized baseline으로 예상과 다를 수 있다.

## 주의사항 / 실무 팁

- webfont 로딩 전후의 baseline을 확인한다.
