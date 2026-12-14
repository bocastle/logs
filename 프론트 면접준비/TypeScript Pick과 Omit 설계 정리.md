# TypeScript Pick과 Omit 설계 정리

## 핵심 요약

- Pick으로 공개 응답의 허용 필드를 열거하면 User에 새 내부 필드가 추가돼도 자동 노출되지 않는다.
- Omit<User, 'password'>는 원본에 새 secret 필드가 추가되면 그 필드를 자동 포함해 공개 DTO에 위험하다.
- 외부 응답은 Pick 기반 allowlist 타입과 같은 필드만 복사하는 명시적 mapper를 사용한다.

## 개념 설명

`Pick`은 필요한 필드만 고르고 `Omit`은 제외할 필드를 제거해 원본 타입에서 파생 타입을 만든다.

보안상 숨길 필드는 `Omit`만 믿기보다 응답 생성 코드에서 실제 제거 로직과 테스트를 함께 둔다.

## 예시

```ts
type PublicUser = Pick<User, "id" | "name" | "avatarUrl">;
type CreateUser = Omit<User, "id" | "createdAt">;
```

공개 응답과 생성 입력의 필드 범위를 원본 User 기준으로 명확히 나눈다.

## 면접 답변 예시

> 원본 property 타입을 재사용해 같은 필드의 optional 여부와 value 변경을 파생 계약에 반영한다. Pick과 Omit은 중첩 객체 내부 필드까지 선택하지 않아 profile 안의 민감 정보는 별도 모델링이 필요하다. CreateUserInput과 PublicUser처럼 목적을 나타내는 alias를 붙여 어떤 방향의 파생인지 드러낸다.

## 장점

- Omit으로 생성 입력에서 server-managed id와 timestamp를 제외해 호출자가 보낼 수 없는 값을 표현한다.

## 단점

- 타입에서 필드를 제외해도 object spread로 만든 런타임 값에는 해당 property가 남을 수 있다.

## 주의사항 / 실무 팁

- 금지 필드가 직렬화 결과에 없는지 런타임 테스트하고 잘못된 입력 필드는 타입 테스트로 거부한다.
