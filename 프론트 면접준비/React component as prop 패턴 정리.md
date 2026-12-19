# React component as prop 패턴 정리

## 핵심 요약

- ComponentType prop으로 아이콘이나 empty view를 받으면 조건문 없이 같은 layout에 구현을 교체한다.
- 렌더 함수 안에서 새 component 함수를 만들어 prop으로 넘기면 타입 정체성이 매번 바뀌어 subtree가 remount된다.
- `ComponentType<IconProps>`처럼 컨테이너가 제공할 정확한 prop 계약을 component prop 타입에 적는다.

## 개념 설명

component as prop 패턴은 렌더링할 컴포넌트 타입을 prop으로 받아 레이아웃이나 동작을 재사용하는 방식이다.

전달받은 컴포넌트에 어떤 props를 줄지 타입으로 고정하고, 매 렌더 새 컴포넌트 함수를 만들지 않게 한다.

## 예시

```tsx
function EmptyState({ Icon }: { Icon: ComponentType<{ size: number }> }) {
  return <Icon size={24} />;
}
```

아이콘 구현은 호출자가 고르지만 EmptyState가 요구하는 prop 계약은 유지된다.

## 면접 답변 예시

> 호출자가 제품 문맥에 맞는 표현을 고르고 컨테이너는 spacing과 동작 책임을 재사용한다. 이미 만든 element와 컴포넌트 타입을 같은 prop에서 받으면 누가 props를 주입하는지 API가 모호해진다. element slot과 component factory가 모두 필요하면 서로 다른 prop 이름으로 분리해 호출 방식을 명확히 한다.

## 장점

- 요구 prop을 generic P로 연결해 전달 컴포넌트가 size와 label 계약을 받을 수 있는지 컴파일한다.

## 단점

- ComponentType<any>로 선언하면 컨테이너가 넘기는 prop과 실제 컴포넌트 요구 사항의 검사가 사라진다.

## 주의사항 / 실무 팁

- 교체 컴포넌트는 모듈 범위에 선언하거나 안정적인 import를 전달해 render마다 새 타입을 만들지 않는다.
