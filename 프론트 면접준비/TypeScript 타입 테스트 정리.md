# TypeScript 타입 테스트 정리

## 핵심 요약

- expectTypeOf로 양성 경로의 반환 타입과 추론된 generic 인자를 고정하면 런타임 테스트가 보지 못한 계약 회귀를 잡는다.
- `@ts-expect-error`가 가리키던 오류가 사라지면 unused directive 오류가 나므로 원인을 검토하지 않고 지시자를 옮기면 회귀를 숨긴다.
- 각 기능에 성공해야 하는 양성 경로, 실패해야 하는 음성 경로, 경계 generic 추론을 최소 fixture로 둔다.

## 개념 설명

TypeScript 타입 테스트는 런타임 테스트가 잡지 못하는 공개 타입 계약과 추론 결과를 고정하는 검증이다.

`expectTypeOf`, `tsd`, `@ts-expect-error`로 허용되는 호출과 막혀야 하는 호출을 함께 기록한다.

## 예시

```ts
expectTypeOf(client.getUser("1")).resolves.toEqualTypeOf<User>();
// @ts-expect-error id는 string이어야 한다.
client.getUser(1);
```

라이브러리 타입 변경이 사용자 코드의 추론을 깨뜨리는지 CI에서 확인할 수 있다.

## 면접 답변 예시

> 허용 호출과 거부 호출을 함께 CI에서 컴파일해 공개 API가 넓어지거나 좁아지는 변경을 모두 감지한다. TypeScript 한 버전의 세부 오류 문구에 snapshot을 맞추면 compiler 업그레이드마다 계약과 무관한 수정이 발생한다. 지원하는 최소 및 최신 TypeScript 버전에서 d.ts fixture를 컴파일해 inference 차이와 하위 호환성을 확인한다.

## 장점

- `@ts-expect-error`는 타입 이름이 아니라 다음 줄에 컴파일 오류가 반드시 있어야 한다고 선언하는 주석 지시자다.

## 단점

- 검사 대상 값이 any이면 expectTypeOf assertion도 의미 있는 추론 실패를 통과시킬 수 있다.

## 주의사항 / 실무 팁

- `// @ts-expect-error: id는 string`처럼 실패 이유를 적고 지시자가 바로 다음 한 줄만 검증하게 배치한다.
