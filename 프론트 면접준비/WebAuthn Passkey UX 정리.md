# WebAuthn Passkey UX 정리

## 핵심 요약

- 사용자가 계정마다 인증 수단을 먼저 고르지 않아도 된다.
- passkey만 강조하고 복구 수단을 준비하지 않으면 기기 분실 시 계정이 잠긴다.
- 계정 설정에서 등록된 passkey의 이름, 생성 시각, 삭제 기능을 제공한다.

## 개념 설명

WebAuthn Passkey UX는 discoverable credential을 등록하고 조건부 자동완성으로 로그인하며 사용자가 기기 변경·삭제·복구 상황에서도 계정을 관리하게 하는 인증 경험이다.

username 입력에 `autocomplete='username webauthn'`을 두고 `mediation: 'conditional'`로 assertion을 기다리면 사용자가 자동완성 목록에서 passkey를 선택할 수 있다.

## 예시

```ts
if (await PublicKeyCredential.isConditionalMediationAvailable()) {
  const passkey = await navigator.credentials.get({
    publicKey: requestOptions,
    mediation: "conditional",
  });
  if (passkey) await verifyPasskey(passkey);
}
```

conditional mediation은 일반 username·password 폼을 막지 않은 채 discoverable credential 선택지를 자동완성에 추가한다.

## 면접 답변 예시

> 피싱 저항성 로그인을 기존 폼에 점진적으로 추가할 수 있다. 조건부 요청을 중복 실행하면 대기 중인 인증 흐름이 충돌한다. 페이지당 conditional mediation 요청을 하나만 유지하고 AbortSignal로 정리한다.

## 장점

- 동기화 passkey와 기기 내 authenticator를 같은 로그인 UI에서 제시할 수 있다.

## 단점

- 서버에서 삭제한 credential이 authenticator 선택 목록에는 남을 수 있다.

## 주의사항 / 실무 팁

- 복구 경로는 비밀번호보다 약한 인증으로 자동 강등되지 않게 설계한다.
