# React ref as prop 정리

## 핵심 요약

- React 19의 ref as prop은 함수 컴포넌트가 forwardRef wrapper 없이 ref 계약을 직접 선언하게 한다.
- React 18 런타임과 이전 types를 지원하면서 ref prop만 사용하면 함수 컴포넌트에 ref가 전달되지 않는다.
- package의 최소 React 및 @types/react 버전을 ref prop 지원 수준과 맞추고 호환 범위를 명시한다.

## 개념 설명

React ref as prop은 ref 전달을 컴포넌트 prop 계약 안에서 더 직접적으로 다루는 최신 React 패턴이다.

DOM 노드를 노출할지 imperative handle만 노출할지 결정해 캡슐화를 유지해야 한다.

## 예시

```tsx
function TextInput({ ref, ...props }: ComponentProps<"input">) {
  return <input ref={ref} {...props} />;
}
```

호출자는 커스텀 입력에도 ref를 넘길 수 있지만 컴포넌트가 공개할 대상은 명확해야 한다.

## 면접 답변 예시

> 일반 prop 조합과 같은 위치에서 ref를 전달해 고차 컴포넌트와 wrapper의 타입 흐름을 단순화한다. ref를 rest prop과 별도 경로에서 동시에 전달하면 어느 ref가 실제 node를 받는지 충돌할 수 있다. callback ref의 연결 및 null 해제, object ref의 focus, legacy consumer 빌드를 migration 테스트로 확인한다.

## 장점

- ComponentPropsWithRef로 native input prop을 확장하면 이벤트와 ref 대상 타입을 한 인터페이스에서 재사용한다.

## 단점

- DOM node를 무조건 공개하면 내부 element를 바꾸는 리팩터링이 모든 소비자의 ref 코드를 깨뜨린다.

## 주의사항 / 실무 팁

- 외부에는 필요한 node 타입이나 작은 imperative handle만 노출하고 내부 ref는 별도로 유지한다.
