# CSS scroll restoration UX 정리

## 핵심 요약

- 세부 화면에서 목록으로 돌아와도 읽던 위치를 유지한다.
- 컨텐츠 높이가 준비되기 전에 복귀하면 다른 위치로 밀린다.
- push navigation·popstate·reload·bfcache를 나눠 테스트한다.

## 개념 설명

scroll restoration UX는 뒤로·앞으로 탐색, SPA route 이동, 필터 변경 후 사용자가 읽던 맥락의 scroll 위치로 예측 가능하게 돌아오도록 하는 설계다.

문서 navigation은 브라우저 `history.scrollRestoration = 'auto'`를 우선하고 SPA가 manual 복귀를 쓰면 history entry key별 위치를 저장한 뒤 레이아웃이 준비된 시점에 복귀한다.

## 예시

```js
history.scrollRestoration = "manual";
saveScroll(location.key, scrollX, scrollY);
await routeContentReady();
scrollTo(saved.x, saved.y);
```

virtualized list의 크기와 route 컨텐츠가 준비된 후 history entry의 위치로 복귀한다.

## 면접 답변 예시

> Scroll restoration은 history로 돌아올 때 사용자가 보던 item과 위치를 복원해 탐색 맥락을 이어 주는 UX입니다. 문서 탐색과 bfcache에서는 browser의 자동 복원을 우선하고 SPA가 직접 관리할 때만 history entry별 item key와 offset을 저장하겠습니다. Image, font와 virtualized row 높이가 준비되기 전에 pixel 위치를 적용하면 화면이 다시 밀리므로 target item을 render한 뒤 복원하고 scroll anchoring과 충돌하지 않는지 확인합니다. Back·forward, reload, filter 변경과 bfcache를 나눠 테스트하며 keyboard 사용자의 focus가 scroll과 다른 맥락에 남지 않게 합니다.

## 장점

- 필터·tab·route별 탐색 맥락을 복구한다.

## 단점

- 모든 navigation에 manual scroll top을 적용하면 브라우저 기대를 깨뜨린다.

## 주의사항 / 실무 팁

- virtualized list는 pixel 위치보다 item key를 함께 저장한다.
