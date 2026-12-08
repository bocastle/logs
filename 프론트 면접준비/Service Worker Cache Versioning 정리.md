# Service Worker Cache Versioning 정리

## 핵심 요약

- 배포 자산 집합을 하나의 이름으로 추적할 수 있다.
- 공유 prefix를 잘못 잡으면 다른 기능의 cache까지 삭제할 수 있다.
- cache 이름에 앱 namespace와 빌드 버전을 함께 넣는다.

## 개념 설명

Service Worker Cache Versioning은 배포 단위의 cache 이름을 사용해 새 정적 자산 집합을 설치하고 이전 CacheStorage 항목을 활성화 시점에 제거하는 정책이다.

새 worker의 install에서 새 버전을 채운 뒤 `activate` 이벤트의 waitUntil 안에서 허용 목록에 없는 cache를 `caches.delete`하면 현재 버전만 남길 수 있다.

## 예시

```js
const CACHE = "bocelog-static-v18";
self.addEventListener("install", (event) => {
  event.waitUntil(caches.open(CACHE).then((cache) => cache.addAll(PRECACHE)));
});
self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((keys) => Promise.all(
      keys.filter((key) => key.startsWith("bocelog-static-") && key !== CACHE)
        .map((key) => caches.delete(key)),
    )),
  );
});
```

CacheStorage 전체를 지우지 않고 앱 prefix와 버전을 확인한 cache만 삭제한다. install의 precache가 실패하면 새 버전은 활성화되지 않는다.

## 면접 답변 예시

> 문제 발생 시 cache 버전과 배포 버전을 연결해 조사하기 쉽다. 대용량 precache 실패가 전체 worker 설치를 막을 수 있다. 필수 shell과 지연 캐시 자산을 나눠 install 실패 범위를 줄인다.

## 장점

- activate 시점에 오래된 정적 파일을 결정적으로 정리할 수 있다.

## 단점

- URL만 바뀌지 않은 자산은 새 cache에도 오래된 HTTP 응답이 들어갈 수 있다.

## 주의사항 / 실무 팁

- 삭제 대상은 명시된 prefix와 현재 버전을 모두 비교한다.
