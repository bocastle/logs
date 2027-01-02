# RSC 데이터 경계가 성능에 미치는 영향 진단하기 정리

## 핵심 요약

- RSC 도입 효과는 클라이언트 번들뿐 아니라 TTFB, LCP, 서버 처리 시간, RSC payload와 데이터 요청 waterfall을 함께 측정해야 한다.
- Client Component 경계를 위로 올리면 JavaScript와 hydration 범위가 늘고, 서버 조회를 직렬로 배치하면 TTFB가 길어질 수 있다.
- 개발 모드의 체감만으로 판단하지 말고 production build와 실제 네트워크 조건에서 변경 전후를 비교한다.

## 개념 설명

Server Component는 컴포넌트 코드를 브라우저 번들에서 덜어낼 수 있지만 데이터 조회와 렌더링 비용이 사라지는 것은 아니다. 서버에서 독립적인 요청을 순서대로 기다리면 waterfall이 생기고, 느린 데이터가 상위 경계를 막으면 첫 응답과 주요 콘텐츠 표시가 늦어진다. 반대로 상위에 `'use client'`를 붙이면 해당 모듈 그래프가 클라이언트로 이동해 다운로드와 hydration 비용이 커질 수 있다.

따라서 진단은 사용자 지표와 내부 지표를 연결한다. 브라우저에서는 LCP와 INP, 전송된 JavaScript와 RSC payload를 보고, 서버에서는 데이터 소스별 지연, 캐시 적중률, 렌더링 시간을 본다. TTFB가 길지만 클라이언트 JavaScript는 작다면 서버 waterfall이나 캐시를, TTFB는 괜찮지만 INP가 나쁘다면 client island의 크기와 렌더링 비용을 우선 의심할 수 있다.

## 예시

```tsx
export default async function Dashboard() {
  const userPromise = getUser();
  const noticesPromise = getNotices();
  const [user, notices] = await Promise.all([userPromise, noticesPromise]);

  return <DashboardView user={user} notices={notices} />;
}
```

서로 의존하지 않는 조회를 동시에 시작해 불필요한 직렬 대기를 줄인 예다. 다만 모든 요청을 무조건 `Promise.all`로 묶으면 가장 느린 요청이 전체를 막을 수 있다. 중요한 콘텐츠와 부가 영역의 우선순위가 다르면 `Suspense` 경계를 나눠 먼저 준비된 부분을 스트리밍하는 편이 낫다.

## 면접에서 어떻게 말하면 좋을까?

경계 변경이 어느 비용을 어디로 옮겼는지 말하는 것이 핵심이다. 번들 감소, 서버 지연, 데이터 waterfall, 사용자 상호작용 지표를 순서대로 확인하고, 한 번에 하나의 경계만 바꿔 재측정한다고 설명한다.

## 면접 답변 예시

> RSC가 성능에 좋다고 먼저 결론 내리지 않고, 변경 전후의 클라이언트 JavaScript, RSC payload, TTFB, LCP와 INP를 같이 봅니다. TTFB가 늘었다면 서버 데이터 요청의 waterfall과 캐시 적중률을 확인하고, INP가 나쁘다면 Client Component 경계가 너무 큰지 봅니다. 독립 조회는 병렬로 시작하고 느린 부가 영역은 Suspense로 분리한 뒤 production 환경에서 다시 측정하겠습니다.

## 장점

- 서버 대기와 클라이언트 실행 비용을 분리해 실제 병목에 맞는 조치를 고를 수 있다.
- client boundary가 의도치 않게 커지는 회귀를 번들 지표로 발견할 수 있다.
- 스트리밍과 병렬 조회의 효과를 사용자 지표로 검증할 수 있다.

## 단점

- RSC payload와 서버 렌더링 시간을 관측하려면 프레임워크별 계측이 필요하다.
- 캐시가 따뜻한 로컬 환경과 실제 첫 방문 성능은 크게 다를 수 있다.
- 한 지표를 개선하면서 서버 비용이나 데이터 신선도가 나빠질 수 있다.

## 주의사항 / 실무 팁

- 개발 서버의 중복 렌더링과 디버그 오버헤드를 성능 결과로 사용하지 않는다.
- 평균만 보지 말고 느린 데이터 소스가 드러나는 p95와 지역·디바이스별 분포를 확인한다.
- 성능 개선을 위해 캐시를 늘릴 때는 재검증 조건과 허용 가능한 stale 시간을 함께 기록한다.
