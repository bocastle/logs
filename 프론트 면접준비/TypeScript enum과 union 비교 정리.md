# TypeScript enum과 union 비교 정리

## 핵심 요약

- 문자열 literal union은 런타임 객체를 추가하지 않고 JSON status 값과 바로 호환된다.
- 일반 enum은 JavaScript 출력을 만들므로 타입만 필요했던 코드에서도 bundle과 interop 표면이 생긴다.
- 대부분의 직렬화 상태는 const 배열을 런타임 원본으로 두고 `typeof values[number]` union을 파생한다.

## 개념 설명

TypeScript enum은 런타임 객체를 만들 수 있고 문자열 literal union은 타입 수준의 값 집합만 표현한다.

번들 크기, interop, 자동완성, 직렬화 값을 기준으로 공개 API에는 literal union을 선호하는 경우가 많다.

## 예시

```ts
type Role = "admin" | "editor" | "viewer";
const roleLabels: Record<Role, string> = { admin: "관리자", editor: "편집자", viewer: "조회자" };
```

문자열 union은 JSON 값과 바로 맞고 Record로 누락된 label을 확인할 수 있다.

## 면접 답변 예시

> enum은 런타임 namespace와 값 목록이 실제로 필요한 API에서 이름 있는 상수를 제공한다. literal union만 선언하면 런타임 순회 목록이 없어서 별도 배열과 값 집합이 서로 달라질 수 있다. 공개 package에서는 const enum을 피하고 소비자가 실제 값과 타입을 같은 버전에서 가져오게 한다.

## 장점

- Record<Status, Label>을 사용하면 union 멤버별 label 누락을 컴파일 단계에서 찾는다.

## 단점

- const enum을 라이브러리 선언에 노출하면 소비자의 compiler 옵션과 버전 차이로 값 인라인이 어긋날 수 있다.

## 주의사항 / 실무 팁

- 런타임 namespace, 역참조, 기존 API 호환이 필요할 때만 enum을 선택하고 생성 출력을 확인한다.
