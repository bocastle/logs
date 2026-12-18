# API Pagination Token 만료 정리

## 핵심 요약

- 서버가 무기한 cursor 상태를 보관하지 않아도 된다.
- 만료 시간이 너무 짧으면 긴 목록 탐색 중 사용자가 자주 끊긴다.
- 목록 성격에 맞춰 `expires_in`을 문서화한다.

## 개념 설명

API Pagination Token 만료는 오래된 cursor가 무한히 재사용되지 않도록 유효 시간을 두는 정책이다.

토큰 안에 정렬 기준, 필터 해시, `exp`를 서명해 넣고 만료되면 400 또는 410 계열 오류로 첫 페이지 재조회 흐름을 안내한다.

## 예시

```json
{"cursor":"signed(created_at,id,filter_hash,exp)","expires_in":900}
```

`exp`가 있으면 오래된 검색 조건과 현재 데이터 상태가 멀어졌을 때 명확히 다시 시작시킬 수 있다.

## 면접 답변 예시

> Pagination token은 정렬 key, filter와 다음 위치를 이어 주는 opaque cursor이므로 무기한 재사용보다 목록 성격에 맞는 만료 정책을 두겠습니다. Token에는 filter hash와 expiry를 무결성 보호해 넣고 민감한 조건이 드러날 수 있으면 단순 base64가 아니라 server state나 encryption을 사용합니다. 만료, filter 불일치와 잘못된 signature를 서로 다른 안정적인 application code로 내려 client가 첫 페이지부터 다시 시작할지 판단하게 합니다. Cursor가 유효해도 데이터 변경 중 완전한 snapshot을 보장하는 것은 아니므로 중복·누락 허용 수준과 stable tie-breaker를 API 계약에 함께 문서화합니다.

## 장점

- 오래된 링크로 인한 혼란을 줄인다.

## 단점

- 서명하지 않은 토큰은 조작된 범위 조회에 악용될 수 있다.

## 주의사항 / 실무 팁

- 필터 해시가 다르면 토큰을 거부한다.
