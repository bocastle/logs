# Web Worker Pool 정리

## 핵심 요약

- worker 생성 비용을 여러 작업에 나눠 부담할 수 있다.
- hardwareConcurrency를 그대로 쓰면 메인 스레드와 다른 탭의 CPU 여유가 사라질 수 있다.
- 실제 기기 측정으로 pool 최대값을 보수적으로 제한한다.

## 개념 설명

Web Worker pool은 제한된 worker 인스턴스와 대기 queue를 공유해 CPU 작업 수가 기기의 처리 능력을 넘지 않게 하는 실행 구조다.

`navigator.hardwareConcurrency`를 상한 힌트로 사용하되 메인 스레드 여유를 남긴 작은 pool을 만들고, worker가 작업을 끝낼 때 queue에서 다음 job을 하나만 꺼낸다.

## 예시

```ts
const size = Math.max(1, Math.min(4, (navigator.hardwareConcurrency ?? 2) - 1));
const workers = Array.from({ length: size }, () => createIdleWorker());

function schedule(job: Job) {
  queue.push(job);
  dispatchToIdleWorker(workers, queue);
}
```

논리 프로세서 수보다 하나 적고 최대 4개인 pool을 구성한다. dispatch 함수는 idle worker가 있을 때만 queue의 선두 작업을 할당한다.

## 면접 답변 예시

> queue 길이와 처리 시간을 backpressure 지표로 사용할 수 있다. 종료된 worker를 idle 목록에 남기면 작업이 유실된다. worker 실패 시 실행 중 job을 명시적으로 실패시키고 인스턴스를 교체한다.

## 장점

- 동시에 실행할 CPU 작업 수를 한곳에서 통제할 수 있다.

## 단점

- 긴 작업이 queue 앞을 막으면 짧은 상호작용 작업도 늦어진다.

## 주의사항 / 실무 팁

- 작업 우선순위나 최대 실행 시간을 queue 정책에 포함한다.
