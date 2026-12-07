# Database Page Cache 정리

## 핵심 요약

- hot page의 storage latency를 피한다.
- 큰 scan이 cache pollution을 만든다.
- hit ratio와 physical read bytes를 함께 본다.

## 개념 설명

database page cache는 자주 읽는 storage page를 DB buffer pool과 OS cache에 보관해 disk I/O를 줄이는 메모리 계층이다.

page가 buffer pool에 있으면 logical read로 처리되고 miss면 storage에서 가져오므로 cache hit ratio, physical reads, working set을 함께 봐야 한다.

## 예시

```text
logical reads=1,000,000 physical reads=80,000
cache hit ratio=92%
working set=140GB buffer pool=96GB
```

cache hit ratio가 높아도 전체 query가 매우 많으면 physical I/O가 클 수 있고 sequential scan은 useful page를 밀어낼 수 있다.

## 면접 답변 예시

> Database page cache는 자주 쓰는 table·index page를 DB buffer와 경우에 따라 OS cache에 보관해 physical I/O를 줄이는 계층입니다. Hit ratio 하나만 높다고 안심하지 않고 logical read 총량, physical read bytes, storage latency와 working set을 함께 보겠습니다. 큰 scan이 hot page를 밀어내는지 table·index별 residency와 query plan으로 확인하고 필요하면 replica나 분석 workload로 격리합니다. Memory 증설 전후에는 cold·warm cache 조건을 나눠 같은 query를 측정하며 나쁜 plan이나 과도한 read 자체를 cache로 숨기지 않습니다.

## 장점

- 반복 OLTP read의 처리량을 높인다.

## 단점

- 메모리 증설만으로 나쁜 query plan은 해결되지 않는다.

## 주의사항 / 실무 팁

- table·index별 cache residency를 샘플링한다.
