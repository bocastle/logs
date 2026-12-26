# React 서버 액션 보안 경계 정리

## 핵심 요약

- 서버 액션 내부의 인증과 인가는 UI 노출 여부와 무관하게 모든 직접 호출에 같은 보안 규칙을 적용한다.
- 버튼을 숨기는 것만으로 권한을 처리하면 공격자가 action endpoint를 직접 호출해 다른 역할의 작업을 실행한다.
- 각 action 시작에서 세션 인증을 확인하고 대상 resource별 인가를 조회한 뒤에만 mutation transaction을 연다.

## 개념 설명

React 서버 액션 보안 경계는 클라이언트에서 호출할 수 있는 서버 함수가 인증, 권한, 입력 검증을 직접 수행해야 한다는 기준이다.

action은 서버에서 실행되지만 노출된 엔드포인트처럼 호출될 수 있으므로 세션 확인, CSRF 고려, idempotency를 함께 둔다.

## 예시

```tsx
export async function deletePost(formData: FormData) {
  const user = await requireUser();
  await assertCanDelete(user, String(formData.get("postId")));
}
```

UI에서 버튼을 숨겨도 action 내부 권한 검사를 생략하면 직접 호출에 취약해진다.

## 면접 답변 예시

> idempotency key와 감사 로그를 함께 남겨 재시도 가능한 mutation의 중복 효과와 행위 주체를 추적한다. Origin과 CSRF 방어 없이 cookie 인증 mutation을 허용하면 사용자가 방문한 외부 사이트가 의도치 않은 요청을 보낼 수 있다. SameSite cookie, Origin 검증, framework의 CSRF 보호를 배포 환경에서 확인하고 중복 요청 및 권한 거부를 보안 테스트한다.

## 장점

- 입력 schema와 소유권 검사를 action 경계에 두면 조작된 FormData가 도메인 명령으로 들어가기 전에 거부된다.

## 단점

- 클라이언트가 보낸 resource id를 세션 소유권과 비교하지 않으면 인증된 사용자가 다른 사용자의 데이터를 변경한다.

## 주의사항 / 실무 팁

- FormData는 allowlist schema로 파싱하고 금액, 역할, owner처럼 서버가 결정할 값은 클라이언트 입력을 무시한다.
