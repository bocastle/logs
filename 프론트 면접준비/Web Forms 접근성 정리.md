# Web Forms 접근성 정리

## 핵심 요약

- 스크린 리더 사용자가 필드 목적과 오류를 이해한다.
- placeholder만 label로 쓰면 입력 후 목적이 사라진다.
- 키보드만으로 입력·선택·제출·오류 수정을 완료한다.

## 개념 설명

Web Forms 접근성은 각 컨트롤에 명확한 label과 명령 방식을 제공하고, 그룹·필수·오류·도움말 관계를 semantic HTML과 ARIA로 전달하는 폼 설계다.

`label`/`for`, `fieldset`/`legend`, `autocomplete`, native input type을 기본으로 쓰고 오류는 `aria-invalid`와 `aria-describedby`로 필드에 연결한다.

## 예시

```html
<label for="email">이메일</label>
<input id="email" name="email" aria-invalid="true" aria-describedby="email-error" />
<p id="email-error">올바른 이메일을 입력하세요.</p>
```

오류 텍스트를 input의 description으로 연결해 시각 위치와 보조 기술 관계를 맞춘다.

## 면접 답변 예시

> Accessible form은 각 control의 목적, 입력 형식과 오류를 visual UI와 보조 기술에 같은 관계로 전달해야 합니다. Native label, input type, autocomplete와 `fieldset`·`legend`를 우선하고 도움말·오류는 `aria-describedby`, 잘못된 상태는 `aria-invalid`로 연결하겠습니다. 제출 실패 때 상단 오류 요약에 focus를 보내고 각 link가 해당 field로 이동하게 하되 입력 중 매번 focus를 빼앗지는 않습니다. Keyboard, screen reader, zoom과 autofill로 입력부터 제출·오류 수정까지 완료하고 색만으로 필수나 오류를 구분하지 않는지 테스트합니다.

## 장점

- label 클릭과 넓은 hit area로 pointer UX도 개선한다.

## 단점

- 오류를 색으로만 표시하면 구분할 수 없는 사용자가 있다.

## 주의사항 / 실무 팁

- 그룹 label은 `fieldset`/`legend`를 우선한다.
