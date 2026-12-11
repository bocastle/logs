# Web App Offline Fallback 정리

## 핵심 요약

- 최초 방문 뒤 네트워크가 끊겨도 사용자에게 설명 가능한 문서를 제공한다.
- 모든 fetch 실패에 HTML을 반환하면 API JSON 파싱 오류가 생긴다.
- install에서 offline.html과 최소 스타일 자산을 원자적으로 precache한다.

## 개념 설명

Web App Offline Fallback은 navigation 요청이 네트워크와 저장된 페이지 모두에서 실패할 때 앱이 미리 캐시한 제한 안내 문서를 반환하는 Service Worker 전략이다.

fetch 이벤트에서 `request.mode === 'navigate'`인 문서 요청만 catch하고 CacheStorage의 `/offline.html`을 반환해야 API 오류가 HTML 응답으로 위장되지 않는다.

## 예시

```js
self.addEventListener("fetch", (event) => {
  if (event.request.mode !== "navigate") return;
  event.respondWith(
    fetch(event.request).catch(async () => {
      const fallback = await caches.match("/offline.html");
      return fallback ?? Response.error();
    }),
  );
});
```

navigate 요청에만 offline.html을 사용하고 fallback이 캐시에 없으면 Response.error를 반환한다. JSON API 실패는 호출 코드가 별도로 처리한다.

## 면접 답변 예시

> 오프라인 안내 화면을 작은 정적 자산으로 독립 관리할 수 있다. 인증이 필요한 페이지의 내용을 캐시하면 다른 사용자가 볼 위험이 있다. 개인화 데이터는 대체 문서에 포함하지 않고 재연결 후 다시 요청한다.

## 장점

- 문서 탐색과 API 요청의 실패 형식을 명확히 분리한다.

## 단점

- offline.html의 CSS나 아이콘을 캐시하지 않으면 안내 화면도 깨질 수 있다.

## 주의사항 / 실무 팁

- request.mode와 destination으로 문서 탐색만 선별한다.
