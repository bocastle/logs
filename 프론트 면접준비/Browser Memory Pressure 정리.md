# Browser Memory Pressure 정리

## 핵심 요약

- 저사양 기기에서 캐시와 미디어 품질을 조절할 수 있다.
- 기능을 과하게 줄이면 사용자 경험이 나빠질 수 있다.
- 이미지, canvas, object URL 해제 경로를 점검한다.

## 개념 설명

browser memory pressure는 탭, 이미지, JS heap, GPU 리소스가 기기 한계를 넘으며 성능 저하나 탭 종료로 이어지는 상황이다.

메모리 압박 대응은 이미지 해상도, 캐시 크기, object URL 해제, canvas와 GPU 리소스 정리를 기준으로 설계한다. 기기 메모리 힌트 자체는 플랫폼 모듈의 책임으로 둔다.

## 예시

```js
function trimPreviewCache() {
  for (const url of staleObjectUrls) URL.revokeObjectURL(url);
  imageCache.evictUntilBelow(50_000_000);
}
```

탭 메모리가 커지기 쉬운 미리보기 화면에서 오래된 object URL과 이미지 캐시를 줄이는 예다.

## 면접 답변 예시

> Browser memory pressure는 JS heap뿐 아니라 decoded image, canvas, video와 GPU resource가 함께 기기 한계를 압박하는 상황입니다. 모든 browser에 공통인 신뢰할 만한 pressure event를 전제로 두지 않고 cache에 명시적 상한을 두며 unmount에서 listener, object URL과 GPU resource를 해제하겠습니다. 사용 중인 화면은 유지하고 오래된 preview와 다시 만들 수 있는 data부터 LRU 방식으로 줄여 재다운로드와 decode 폭증을 피합니다. 저사양 device segment에서 long task, GC, page reload·crash와 memory 사용 시나리오를 측정하고 같은 화면 반복 진입 뒤 자원이 기준선으로 돌아오는지 확인합니다.

## 장점

- 메모리 문제를 JS heap만이 아니라 이미지와 GPU까지 넓게 본다.

## 단점

- 메모리 압박 이벤트 지원은 플랫폼마다 다르다.

## 주의사항 / 실무 팁

- 저사양 기기 segment의 crash와 long task를 함께 본다.
