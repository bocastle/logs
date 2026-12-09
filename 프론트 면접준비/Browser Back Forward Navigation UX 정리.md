# Browser Back Forward Navigation UX 정리

## 핵심 요약

- 뒤로가기 시 즉시 화면을 복원한다.
- bfcache 복귀에서 mount와 initialization을 두 번 실행하면 listener가 중복된다.
- `pageshow.persisted`를 로깅해 실제 복귀 비율을 확인한다.

## 개념 설명

Browser back/forward navigation UX는 히스토리로 돌아온 page의 DOM·form·scroll·focus·data freshness를 복원하되 새 navigation처럼 불필요한 로딩을 반복하지 않는 설계다.

`pageshow` event의 `persisted`가 true이면 bfcache에서 복원된 것이므로 전체 초기화 대신 시간 민감 데이터만 재검증한다. scroll과 form state는 브라우저 복원을 우선한다.

## 예시

```js
window.addEventListener("pageshow", (event) => {
  if (event.persisted) refreshStaleBadges();
});
```

bfcache 복귀 시 만료될 수 있는 badge만 갱신하고 목록의 scroll과 입력 상태는 유지한다.

## 면접 답변 예시

> 복원 성능과 데이터 freshness를 함께 다룬다. 보안 민감 화면은 복원 후 인증 상태를 재확인해야 한다. form·scroll·focus·socket 상태를 back·forward로 반복 테스트한다.

## 장점

- 사용자가 읽던 위치와 입력 맥락을 유지한다.

## 단점

- 모든 데이터를 재로드하면 복원 속도와 scroll 안정성을 잃는다.

## 주의사항 / 실무 팁

- full reset과 stale data refresh를 별도 경로로 나눈다.
