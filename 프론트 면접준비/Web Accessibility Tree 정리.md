# Web Accessibility Tree 정리

## 핵심 요약

- DOM 구조가 보조 기술에 전달되는 방식을 설명한다.
- DOM에 있다고 항상 accessibility tree에 노출되는 것은 아니다.
- native semantic 요소를 우선한다.

## 개념 설명

Web Accessibility Tree는 브라우저가 DOM과 CSS를 role·name·description·state·relation의 보조 기술용 구조로 변환한 결과다.

native HTML semantics, ARIA, 텍스트, 렌더링 상태가 accessibility object를 만들고 OS accessibility API를 통해 스크린 리더와 자동화 도구에 전달된다.

## 예시

```html
<label for="email">이메일</label>
<input id="email" required aria-describedby="email-help" />
<p id="email-help">회사 계정을 입력하세요.</p>
```

input은 textbox role, `이메일` accessible name, help description, required state를 가진 accessibility node로 노출된다.

## 면접 답변 예시

> Accessibility tree는 browser가 DOM, CSS와 ARIA를 role, name, description, state와 relation으로 계산해 보조 기술에 전달하는 구조입니다. DOM에 있어도 `display: none`, `hidden`이나 `inert` 상태면 제외될 수 있고 반대로 CSS pseudo-content가 환경에 따라 노출될 수 있어 DOM만 보고 판단하지 않겠습니다. Native `button`, `label`과 heading을 우선 사용하고 ARIA는 의미를 덮어쓰는 장식이 아니라 부족한 상태와 관계를 보완하는 데 씁니다. DevTools의 computed role과 name을 확인한 뒤 keyboard와 실제 screen reader에서 focus 순서, 이름과 상태 변경이 기대대로 전달되는지 테스트합니다.

## 장점

- role과 accessible name 문제를 시각 스타일과 분리해 찾는다.

## 단점

- ARIA로 native semantics를 잘못 덮으면 role과 state가 어긋난다.

## 주의사항 / 실무 팁

- DevTools에서 computed role, name, description, state를 확인한다.
