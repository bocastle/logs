# Database Query Timeout과 Statement Timeout 정리

## 핵심 요약

- timeout 책임을 client와 server 계층에 나눠 둔다.
- timeout 순서가 뒤집히면 client가 먼저 connection을 끊는다.
- statement_timeout < query timeout < upstream timeout으로 둔다.

## 개념 설명

query timeout은 application·driver가 특정 query 호출에 부여한 시간 한도이고 statement_timeout은 DB server가 SQL statement 실행 전체를 취소하는 한도다.

server statement_timeout을 client query timeout보다 약간 짧게 두면 server가 먼저 cancellation과 transaction error를 확정하고 client는 정리된 응답을 받을 가능성이 높다.

## 예시

```text
server statement_timeout=2800ms
driver query timeout=3000ms
HTTP upstream budget=3500ms
server cancellation -> driver receives timeout SQLSTATE
```

client query timeout만 만료되면 server SQL이 계속 실행될 수 있고 connection 재사용 전에 protocol sync와 rollback이 필요하다.

## 면접 답변 예시

> Query timeout은 application·driver가 기다리는 한도이고 statement timeout은 DB server가 statement를 중단하는 한도라 책임 계층이 다릅니다. Server timeout을 client timeout보다 조금 짧게 두고 그 바깥에 HTTP deadline과 cleanup 여유를 둬 DB가 먼저 cancellation 결과를 반환하게 하겠습니다. Timeout 뒤 transaction은 오류 상태일 수 있으므로 rollback을 확인하고 protocol이 정리되지 않은 connection은 pool에 그대로 돌려보내지 않습니다. OLTP, report와 batch처럼 query class별 예산을 나누고 SQLSTATE, 실제 server cancel, rollback 시간과 orphan query를 부하 테스트합니다.

## 장점

- orphan query가 DB 자원을 계속 쓰는 일을 줄인다.

## 단점

- 취소 뒤 rollback하지 않으면 transaction이 오류 상태다.

## 주의사항 / 실무 팁

- SQLSTATE와 cancellation 성공을 로그에 남긴다.
