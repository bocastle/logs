# React Error Boundary resetKeys 정리

## 핵심 요약

- route id를 resetKeys에 넣으면 다른 대상 탐색 시 이전 Error Boundary fallback에서 자동으로 벗어난다.
- 매 render 새 객체를 resetKeys에 넣으면 얕은 비교가 계속 달라져 오류 직후 반복 reset이 발생한다.
- resetKeys에는 userId나 query string처럼 오류 입력의 정체성을 나타내는 안정적인 primitive를 넣는다.

## 개념 설명

Error Boundary resetKeys는 특정 입력이 바뀌면 이전 오류 상태를 초기화해 다시 렌더링을 시도하게 하는 계약이다.

라우트 id나 query처럼 오류 원인이 달라지는 값을 reset key로 넣어 같은 boundary가 오래된 fallback에 갇히지 않게 한다.

## 예시

```tsx
<ErrorBoundary resetKeys={[userId]} fallbackRender={RetryPanel}>
  <UserDetail userId={userId} />
</ErrorBoundary>
```

다른 userId로 이동하면 이전 상세 화면의 오류 fallback이 초기화된다.

## 면접 답변 예시

> reset 전후를 telemetry에 기록하면 한 오류 세션에서 사용자 복구가 성공했는지 추적할 수 있다. 오류를 만든 prop이 그대로인 상태에서 reset하면 렌더와 fallback 전환이 반복되어 화면이 깜빡인다. 동일 key 재시도, 다른 key 이동, cache 오류 제거 후 성공을 각각 Error Boundary 통합 테스트로 확인한다.

## 장점

- 같은 boundary 인스턴스를 유지하면서 오류 발생 구간만 새 시도로 전환해 주변 layout state를 보존한다.

## 단점

- boundary state만 지우고 실패한 cache entry를 남기면 자식은 다시 같은 오류를 throw한다.

## 주의사항 / 실무 팁

- onReset에서 관련 query cache와 임시 state를 함께 정리한 뒤 새 요청이 시작되게 한다.
