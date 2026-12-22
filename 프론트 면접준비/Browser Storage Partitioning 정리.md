# Browser Storage Partitioning 정리

## 핵심 요약

- 사이트 간 추적 가능성을 줄인다.
- 임베드 위젯의 로그인과 설정 저장이 예상과 달라질 수 있다.
- 제3자 컨텍스트에서는 저장소 접근 실패를 정상 흐름으로 처리한다.

## 개념 설명

Browser Storage Partitioning은 제3자 추적을 줄이기 위해 저장소를 top-level site 기준으로 나누는 브라우저 개인정보 보호 동작이다.

같은 iframe origin이라도 top-level site가 다르면 저장소 공간이 분리되어 로그인 상태나 설정 공유가 제한될 수 있다.

## 예시

```text
top-level site: news.example
third-party resource: cdn.example/widget.js -> partition A

top-level site: shop.example
third-party resource: cdn.example/widget.js -> partition B
```

동일한 제3자 origin이라도 top-level site가 다르면 다른 partition에 저장될 수 있어 예전처럼 전역 저장소 공유를 기대하기 어렵다.

## 면접 답변 예시

> Storage partitioning은 third-party context의 cookie, cache나 storage를 top-level site 기준으로 나눠 사이트 간 추적과 상태 공유를 제한하는 privacy 동작입니다. 같은 widget origin도 어느 site에 embed됐는지에 따라 별도 저장 공간을 볼 수 있으므로 전역 로그인이나 cache 공유를 당연하게 가정하지 않겠습니다. 저장소 접근 실패와 비어 있는 상태를 정상 경로로 처리하고 꼭 필요한 사용자 로그인 연동만 명시적 gesture와 Storage Access 같은 browser 제공 흐름을 검토합니다. Browser별 대상 storage와 정책 차이를 실제 iframe에서 테스트하고 top-level site별 로그인, 성능과 fallback 결과를 나눠 관찰합니다.

## 장점

- 제3자 iframe의 저장소 접근 범위를 제한한다.

## 단점

- Storage Access API 요청 흐름이 없으면 사용자가 매번 재인증할 수 있다.

## 주의사항 / 실무 팁

- Storage Access API 필요 여부를 검토한다.
