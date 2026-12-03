# Distributed Cache Invalidation 정리

## 핵심 요약

- 여러 인스턴스의 stale read를 줄일 수 있다.
- invalidation event를 잃으면 오래된 값이 남는다.
- cache key와 version을 로그에 함께 남긴다.

## 개념 설명

Distributed Cache Invalidation은 여러 인스턴스와 Redis 같은 공유 캐시에 남은 오래된 값을 언제 어떻게 지울지 정하는 전략이다.

write path에서 cache key를 삭제하거나 version event를 publish하고, consumer는 local cache와 distributed cache를 같은 version 기준으로 갱신한다.

## 예시

```text
DB update user:7 version=42
publish cache.invalidate user:7 version=42
instances delete local user:7 if version < 42
Redis DEL user:7
```

무효화는 삭제 한 번으로 끝나지 않는다. 이벤트 지연, 누락, local cache stale 상태까지 고려해야 한다.

## 면접 답변 예시

> Distributed cache invalidation은 DB가 바뀐 뒤 shared cache와 각 instance의 local cache에서 예전 값을 언제 제거할지 정하는 문제입니다. DB commit과 event publish 사이에서 알림이 유실되지 않도록 outbox나 CDC를 사용하고 event에는 key와 단조 증가 version을 포함하겠습니다. Consumer는 중복과 순서 역전을 허용하되 현재 cache version보다 새 event만 적용하고 지연·누락의 안전망으로 업무 허용 범위에 맞는 TTL을 둡니다. 대량 invalidation 때 origin stampede가 생기지 않도록 jitter와 request coalescing을 준비하고 invalidation lag, stale read와 event failure를 관측합니다.

## 장점

- version 기반으로 오래된 cache write를 감지할 수 있다.

## 단점

- 삭제 폭주가 origin 부하를 키울 수 있다.

## 주의사항 / 실무 팁

- invalidation lag와 stale read count를 지표로 둔다.
