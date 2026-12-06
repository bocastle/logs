# Browser Permission Prompt UX 정리

## 핵심 요약

- 권한 요청과 사용자의 현재 목적을 연결할 수 있다.
- 페이지 진입 직후 prompt를 띄우면 사용자가 이유를 모른 채 차단할 수 있다.
- 권한이 필요한 기능 버튼을 누른 순간에만 설명을 시작한다.

## 개념 설명

Browser Permission Prompt UX는 사용자가 기능을 시작하려는 맥락에서 권한이 필요한 이유와 사용 범위를 먼저 설명하고 브라우저 prompt를 한 번 요청하는 흐름이다.

앱의 `pre-prompt`는 허용 시 얻는 기능과 거절 시 가능한 선택을 설명하고, 실제 요청은 명확한 user gesture 안에서 호출하며 denied 상태에서는 반복 호출하지 않는다.

## 예시

```ts
enableCameraButton.addEventListener("click", async () => {
  const accepted = await showPrePrompt({
    reason: "프로필 사진을 촬영하려면 카메라가 필요합니다.",
  });
  if (!accepted) return;
  await navigator.mediaDevices.getUserMedia({ video: true }); // user gesture 흐름
});
```

기능 버튼의 user gesture 안에서 pre-prompt 동의를 받은 뒤 카메라 요청을 실행한다. denied라면 설정 변경 방법과 파일 업로드 선택지를 보여준다.

## 면접 답변 예시

> 권한 없이 가능한 입력 방법을 같은 흐름에 제시할 수 있다. denied 뒤 반복 요청은 브라우저가 조용히 차단하거나 사용자 불만을 키운다. 거절 상태에서는 설정 안내와 권한 없는 대체 입력을 제공한다.

## 장점

- 거절 전에 데이터 사용 범위를 설명해 신뢰를 높일 수 있다.

## 단점

- 앱 안내를 브라우저 prompt처럼 꾸미면 기만적인 UI가 된다.

## 주의사항 / 실무 팁

- pre-prompt에는 수집 대상과 사용 중지 방법을 짧게 적는다.
