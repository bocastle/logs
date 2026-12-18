# TypeScript satisfies와 excess property check 정리

## 핵심 요약

- satisfies는 fresh 객체 literal의 오타 key에 excess property check를 적용하면서 올바른 key 정보는 보존한다.
- 객체를 넓은 변수로 먼저 저장한 뒤 satisfies를 적용하면 fresh literal에서 기대한 추가 필드 진단이 약해질 수 있다.
- 설정 객체 선언 위치에서 바로 satisfies를 적용해 fresh literal 검사가 작동하는 범위를 유지한다.

## 개념 설명

`satisfies`는 객체 literal이 대상 타입을 만족하는지 확인하면서 excess property check도 적용한다.

타입 단언보다 안전하게 오타 필드를 잡고, 변수의 구체적인 key와 literal 값은 유지한다.

## 예시

```ts
const theme = {
  primary: "#1677ff",
  danger: "#ff4d4f",
} satisfies Record<"primary" | "danger", string>;
```

필수 token key 누락과 오타를 잡으면서 theme.primary는 실제 값 기반으로 추론된다.

## 면접 답변 예시

> 검사 뒤에도 theme.primary의 구체 value 타입이 남아 후속 literal 기반 로직에 사용할 수 있다. spread로 들어온 오타 필드는 literal에 직접 쓴 property와 달리 검사에서 발견되지 않을 수 있다. 직접 오타, spread 오타, 필수 key 누락을 별도 타입 fixture로 만들어 excess property 경계를 기록한다.

## 장점

- as Theme 단언과 달리 계약에 없는 color 철자를 컴파일 오류로 보여 설정 누락을 초기에 잡는다.

## 단점

- 대상 타입에 string index signature가 있으면 임의 key가 계약상 허용되어 excess property가 아니게 된다.

## 주의사항 / 실무 팁

- 허용 key가 유한하면 index signature 대신 구체 property나 Record의 literal key union을 사용한다.
