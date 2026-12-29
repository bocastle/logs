# TypeScript satisfies 기반 설정 객체 정리

## 핵심 요약

- config 객체에 satisfies를 적용하면 mode별 필수 retry와 cache 누락을 선언 위치에서 발견한다.
- `Record<string, ModeConfig>`만 목표로 쓰면 preview와 production처럼 반드시 있어야 할 mode 누락을 잡지 못한다.
- 유한한 Mode union을 정의하고 `satisfies Record<Mode, ModeConfig>`로 모든 환경 구성을 요구한다.

## 개념 설명

TypeScript satisfies 기반 설정 객체는 설정 값의 구체 literal 타입을 보존하면서 전체 schema 충족 여부를 검사하는 패턴이다.

모드별 옵션, feature flag, route meta처럼 key 누락과 값 타입 오류가 운영 장애로 이어지는 영역에 잘 맞는다.

## 예시

```ts
type Mode = "preview" | "production";
type ModeConfig = { retry: number; cache: "off" | "memory" };
const config = {
  preview: { retry: 0, cache: "off" },
  production: { retry: 2, cache: "memory" },
} satisfies Record<Mode, ModeConfig>;
```

모든 Mode가 존재하는지와 각 설정 필드를 확인하면서 `production.cache`의 literal 정보도 유지한다.

## 면접 답변 예시

> schema를 만족하는지 검사하면서 객체의 실제 key를 보존해 환경 이름 자동완성과 안전한 lookup을 제공한다. 설정 객체가 mutable인 상태로 공유되면 compile 시점 계약을 만족했어도 실행 중 필드가 바뀔 수 있다. 운영 중 변경되면 안 되는 설정은 readonly 타입과 freeze를 적용하고 각 mode의 snapshot을 테스트한다.

## 장점

- production.cache가 구체 literal로 남아 설정을 읽는 코드가 가능한 branch를 정확히 추론한다.

## 단점

- satisfies는 process.env나 원격 JSON의 런타임 값을 검증하지 않아 배포 환경의 잘못된 문자열은 통과한다.

## 주의사항 / 실무 팁

- 환경 변수는 시작 시 schema로 파싱해 내부 config를 만든 뒤 오류가 있으면 트래픽을 받기 전에 실패시킨다.
