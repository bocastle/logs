# React Server State와 Client State 분리 정리

## 핵심 요약

- Server State를 query cache에 두면 여러 화면이 같은 원격 데이터와 revalidation 결과를 공유한다.
- 서버 응답을 mount 시 local state로 복사하면 background refetch 뒤에도 화면은 오래된 복사본을 표시한다.
- 값마다 최종 권위, 갱신 주체, 공유 범위, 만료 조건을 적어 Server State와 Client State를 분류한다.

## 개념 설명

React Server State는 원격 소스가 소유한 데이터이고 Client State는 현재 탭의 UI 상호작용이 소유한 값이다.

서버 상태는 캐시, revalidate, mutation invalidation으로 다루고 클라이언트 상태는 즉시성, 포커스, draft 보존을 기준으로 둔다.

## 예시

```tsx
const { data } = useQuery({ queryKey: ["user", id], queryFn: fetchUser });
const [tab, setTab] = useState("profile");
```

사용자 데이터는 서버 캐시가, 선택된 탭은 현재 화면 상태가 관리해 책임이 분리된다.

## 면접 답변 예시

> mutation 뒤 서버 cache를 invalidate하면 원격 소유자의 최신 값과 UI가 다시 일치한다. optimistic Client State를 성공으로 확정한 뒤 mutation이 실패해도 rollback하지 않으면 서버와 화면이 갈라진다. optimistic update에는 이전 cache snapshot과 실패 rollback을 두고 재조회 결과로 최종 일관성을 확인한다.

## 장점

- 선택된 탭과 열린 패널 같은 Client State는 네트워크 왕복 없이 현재 interaction에 즉시 반응한다.

## 단점

- 인증 범위가 다른 데이터를 같은 query key에 저장하면 사용자 전환 시 이전 세션 값이 잠시 노출될 수 있다.

## 주의사항 / 실무 팁

- query key에는 사용자, resource id, filter를 포함하고 로그아웃 시 권한 범위 cache를 제거한다.
