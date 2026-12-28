# React Selective Hydration 정리

## 핵심 요약

- Selective Hydration은 사용자가 클릭한 Navigation 경계를 먼저 활성화해 전체 bundle 실행 전 interaction 지연을 줄인다.
- 서버와 클라이언트 markup이 다르면 우선순위 hydration보다 mismatch 복구가 먼저 필요해 해당 경계의 이점을 잃는다.
- 독립적으로 상호작용 가능한 navigation, search, comments를 의미 있는 Suspense 경계로 나눈다.

## 개념 설명

React Selective Hydration은 SSR HTML 중 사용자가 상호작용한 경계나 우선순위가 높은 경계를 먼저 hydration하는 전략이다.

Suspense boundary와 이벤트 우선순위를 활용해 전체 JavaScript가 준비되기 전에도 중요한 영역을 먼저 활성화한다.

## 예시

```tsx
<Suspense fallback={<NavSkeleton />}>
  <Navigation />
</Suspense>
<Suspense fallback={<CommentsSkeleton />}>
  <Comments />
</Suspense>
```

사용자가 Navigation을 먼저 누르면 해당 경계 hydration이 우선되어 초기 상호작용 지연을 줄인다.

## 면접 답변 예시

> 서버 HTML은 먼저 보이고 React가 event 우선순위에 따라 필요한 subtree를 이어서 hydrate한다. 초기 event replay를 믿고 native script가 DOM을 먼저 변경하면 React가 기대한 target과 실제 node가 달라질 수 있다. 느린 CPU와 network를 에뮬레이션한 E2E에서 초기 HTML 직후 클릭이 유실되지 않고 목표 경계가 먼저 반응하는지 확인한다.

## 장점

- Suspense boundary별로 hydration 작업을 나눠 중요하지 않은 Comments가 핵심 컨트롤의 event 연결을 막지 않는다.

## 단점

- 페이지 전체를 하나의 큰 Suspense boundary로 두면 사용자가 누른 작은 컨트롤만 선택적으로 활성화하기 어렵다.

## 주의사항 / 실무 팁

- 각 경계의 첫 client render를 deterministic하게 유지하고 browser-only 값은 hydration 뒤 effect에서 적용한다.
