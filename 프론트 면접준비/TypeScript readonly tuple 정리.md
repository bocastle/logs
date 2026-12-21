# TypeScript readonly tuple 정리

## 핵심 요약

- readonly tuple은 hook 반환의 slot 타입과 길이를 유지하면서 소비자가 push나 index 대입을 하지 못하게 한다.
- readonly는 런타임 배열을 freeze하지 않으므로 JavaScript 코드나 mutable alias가 내용을 바꿀 수 있다.
- 공개 반환에는 `readonly [min: number, max: number]`처럼 label과 불변 의도를 함께 선언한다.

## 개념 설명

readonly tuple은 길이와 위치 타입이 정해진 배열을 변경 불가능한 참조로 표현한다.

`as const`로 만든 tuple은 readonly가 붙으므로 mutable 배열을 요구하는 API와 구분해야 한다.

## 예시

```ts
const range = [0, 100] as const;
type Range = readonly [min: number, max: number];
```

범위의 순서와 수정 불가 의도를 타입에 남겨 실수로 push하거나 swap하는 코드를 막는다.

## 면접 답변 예시

> 함수 인자를 readonly로 받으면 mutable tuple과 immutable tuple 모두 복사 없이 전달할 수 있다. spread한 tuple을 명시적으로 다시 고정하지 않으면 일반 원소 union 배열로 넓어져 위치 정보가 사라질 수 있다. 확장 가능한 필드 집합은 tuple 뒤에 slot을 계속 붙이지 말고 readonly object 계약으로 전환한다.

## 장점

- as const로 만든 범위 값이 `[min, max]` 순서를 literal 또는 구체 number 위치로 보존한다.

## 단점

- mutable tuple을 요구하는 외부 API에는 readonly 값이 대입되지 않아 불필요한 복사나 단언을 유발할 수 있다.

## 주의사항 / 실무 팁

- 수정하지 않는 helper parameter는 readonly tuple로 받아 호출자가 가진 mutability보다 좁은 요구를 만들지 않는다.
