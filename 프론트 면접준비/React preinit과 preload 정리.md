# React preinit과 preload 정리

## 핵심 요약

- preload는 브라우저가 나중에 발견할 font와 image 다운로드를 일찍 시작해 resource waterfall을 줄인다.
- 사용하지 않을 리소스를 많이 preload하면 현재 화면의 CSS와 fetch가 대역폭 및 connection을 빼앗긴다.
- LCP와 첫 interaction에 직접 필요한 소수 리소스만 선택하고 route별 적중 가능성을 기준으로 힌트를 둔다.

## 개념 설명

React `preload`는 리소스 다운로드를 앞당기고 `preinit`은 스크립트나 스타일의 초기화까지 준비하는 리소스 힌트 API다.

렌더링 경로에서 곧 필요한 폰트, 스타일, 스크립트를 서버 응답 초기에 힌트로 보내 waterfall을 줄인다.

## 예시

```tsx
preload("/fonts/inter.woff2", { as: "font", type: "font/woff2" });
preinit("/app.css", { as: "style" });
```

중요 리소스 발견 시점을 앞당겨 Suspense나 route 전환의 대기 시간을 줄인다.

## 면접 답변 예시

> React 렌더에서 동일한 리소스 힌트를 선언하면 서버가 초기 HTML head에 필요한 우선순위 정보를 보낼 수 있다. 신뢰하지 않은 script를 preinit하면 사용자 동의나 보안 검토 전에 실행 시점이 앞당겨질 수 있다. Performance panel의 initiator와 waterfall에서 발견 시점, 중복 요청, 핵심 리소스 지연을 변경 전후 비교한다.

## 장점

- preinit은 script 실행이나 stylesheet 적용 준비까지 앞당겨 해당 리소스가 필요한 render 경로를 단축한다.

## 단점

- as, crossOrigin, fetchPriority가 실제 요청과 다르면 브라우저가 preload 결과를 재사용하지 않고 다시 다운로드한다.

## 주의사항 / 실무 팁

- 실제 사용 tag와 같은 URL, as, credentials 속성을 전달해 preload cache key를 일치시킨다.
