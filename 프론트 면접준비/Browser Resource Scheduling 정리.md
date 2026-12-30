# Browser Resource Scheduling 정리

## 핵심 요약

- 네트워크 waterfall을 resource 중요도와 연결한다.
- 브라우저 내부 priority를 절대적 실행 보장으로 보면 안 된다.
- discovery time, queueing, request start, response end를 구분한다.

## 개념 설명

Browser Resource Scheduling은 resource type, render blocking 여부, viewport 위치, `preload`, `fetchpriority`, connection 상태를 바탕으로 요청의 발견·queue·fetch 순서를 브라우저가 조정하는 과정이다.

parser가 CSS·script·image를 발견하면 브라우저는 initial priority를 부여하고 layout·viewport·hint 정보로 priority를 바꿀 수 있다. transport multiplexing이 있어도 byte 전송과 CPU 처리 경쟁은 남는다.

## 예시

```text
URL          Initiator   Initial/Final priority   Queueing   Start
/app.css     parser      Highest/Highest          2 ms       18 ms
/hero.avif   parser      Low/High                 35 ms      54 ms
```

request waterfall에 발견 주체, 우선순위 변화, queueing을 함께 남겨 핵심 resource가 지연된 지점을 찾는다.

## 면접 답변 예시

> 힌트 추가 전후 queue 경쟁을 측정한다. 개발 환경의 빠른 cache·network는 실사용자 queueing을 숨긴다. throttling lab과 RUM Resource Timing을 함께 본다.

## 장점

- discovery delay와 priority inversion을 따로 찾는다.

## 단점

- 힌트가 많으면 핵심 resource 간 경쟁이 커진다.

## 주의사항 / 실무 팁

- 핵심 CSS·LCP image·initial JS를 먼저 표시한다.
