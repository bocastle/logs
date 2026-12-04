# React Form Action 패턴 정리

## 핵심 요약

- formAction은 native form 제출과 FormData 직렬화를 사용해 JavaScript 준비 전에도 기본 요청 흐름을 유지한다.
- FormData가 서버에서 왔다는 이유로 신뢰하면 필수 필드, 타입, 권한을 임의 요청으로 우회할 수 있다.
- action 시작에서 schema validation과 세션 권한 검사를 수행하고 허용 필드만 도메인 명령으로 변환한다.

## 개념 설명

React Form Action 패턴은 form submit을 action 함수에 연결해 서버 처리, pending, 오류 반환을 하나의 제출 흐름으로 다루는 방식이다.

FormData를 action에 넘기고 반환 state를 폼 오류 UI에 연결하면 progressive enhancement와 접근성 안내를 함께 챙길 수 있다.

## 예시

```tsx
<form action={formAction}>
  <input name="email" aria-describedby="email-error" />
  <button disabled={pending}>저장</button>
</form>
```

HTML form 흐름을 유지하면서 서버 검증 결과를 필드 오류로 다시 보여줄 수 있다.

## 면접 답변 예시

> 파일과 반복 field를 브라우저 표준 FormData로 전달해 별도 controlled object 변환 코드를 줄인다. 큰 파일과 예상하지 않은 반복 key를 제한 없이 읽으면 메모리 및 처리 시간 공격에 노출된다. 오류 요약, field description, 성공 후 focus 이동을 progressive enhancement 환경과 hydrated 환경 모두에서 테스트한다.

## 장점

- 서버 검증 결과를 action state로 돌려주면 필드 오류, pending, 성공 메시지를 제출 사건과 연결한다.

## 단점

- 재전송 가능한 action에서 결제나 생성 작업을 멱등하게 만들지 않으면 중복 레코드가 생긴다.

## 주의사항 / 실무 팁

- useFormStatus의 pending을 submit control에 연결하면서 서버에도 idempotency key와 중복 방지 제약을 둔다.
