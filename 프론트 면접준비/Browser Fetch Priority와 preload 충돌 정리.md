# Browser Fetch Priority와 preload 충돌 정리

## 핵심 요약

- 늦게 발견되는 핵심 리소스를 앞당길 수 있다.
- high priority를 남발하면 모두의 우선순위가 사라진다.
- 한 viewport의 high 리소스를 몇 개로 제한한다.

## 개념 설명

Fetch Priority와 preload 충돌은 여러 resource hint가 동시에 네트워크 queue에 들어와 핵심 CSS·font·LCP image의 우선순위를 서로 밀어내는 문제다.

preload는 발견 시점을 앞당기고 `fetchpriority`는 발견된 요청의 상대 우선순위를 힌트한다. 같은 URL의 `as`·CORS·type이 일치해야 재사용된다.

## 예시

```html
<link rel="preload" as="image" href="/hero.avif" fetchpriority="high" />
<img src="/hero.avif" fetchpriority="high" alt="제품 주요 화면" />
```

LCP image의 preload와 실제 image 요청 속성을 맞추되 high priority 리소스 수를 제한한다.

## 면접 답변 예시

> Preload는 resource 발견 시점을 앞당기고 `fetchpriority`는 발견된 요청의 상대 우선순위를 browser에 알려 주는 hint입니다. LCP image처럼 정말 늦게 발견되는 소수 자원에만 사용하고 모든 요청을 high로 올려 CSS, font와 서로 경쟁하게 만들지 않겠습니다. Preload의 URL, `as`, type, CORS와 credentials가 실제 element 요청과 다르면 재사용되지 않을 수 있어 DevTools에서 initiator와 중복 transfer를 확인합니다. 변경 전후 LCP와 핵심 CSS 지연을 같은 network 조건에서 비교하고 사용되지 않은 preload warning도 배포 검수에 포함합니다.

## 장점

- 발견 시점과 priority 조정을 따로 최적화한다.

## 단점

- preload와 실제 request 속성이 다르면 중복 다운로드가 생긴다.

## 주의사항 / 실무 팁

- DevTools에서 initial priority, final priority, initiator를 함께 본다.
