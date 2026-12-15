# React Suspense SSR 스트리밍 흐름 정리

## 핵심 요약

- onShellReady에서 준비된 shell을 먼저 보내면 느린 Suspense 데이터가 끝나기 전에 브라우저가 HTML을 표시한다.
- crawler나 정적 생성에도 onShellReady만 사용하면 아직 fallback인 HTML을 완성 문서로 수집할 수 있다.
- 브라우저 응답은 onShellReady에서 status와 content type을 정한 뒤 `pipe(response)`를 호출한다.

## 개념 설명

React Suspense SSR 스트리밍은 서버가 준비된 HTML부터 보내고 늦은 경계는 fallback 뒤에 이어서 채우는 렌더링 흐름이다.

각 Suspense boundary가 스트리밍 단위가 되어 초기 shell을 빨리 보내고 데이터가 준비되면 해당 영역을 교체한다.

## 예시

```tsx
const { pipe } = renderToPipeableStream(
  <Suspense fallback={<FeedSkeleton />}><Feed /></Suspense>,
  { onShellReady() { pipe(response); } },
);
```

shell은 먼저 도착하고 Feed는 준비되는 대로 이어져 초기 대기 시간을 줄인다.

## 면접 답변 예시

> renderToPipeableStream의 pipe를 response에 연결하면 Node stream의 backpressure를 따르며 결과를 전송한다. 브라우저 연결이 끊겼는데 render를 abort하지 않으면 더는 소비할 곳 없는 서버 작업이 timeout까지 계속된다. request close와 서버 timeout에서 abort를 호출하고 onError에 shell 전후 오류를 구분해 기록한다.

## 장점

- 각 boundary가 해결되는 순서대로 후속 chunk를 보내 초기 응답과 전체 콘텐츠 준비 시간을 분리한다.

## 단점

- shell을 보낸 뒤 발생한 오류는 HTTP status를 바꾸기 어려워 boundary UI와 로그에서 별도로 처리해야 한다.

## 주의사항 / 실무 팁

- 완성 HTML이 필요한 bot과 prerender 경로는 onAllReady를 사용해 모든 Suspense boundary가 끝난 뒤 전송한다.
