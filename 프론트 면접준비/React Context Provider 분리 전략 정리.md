# React Context Provider 분리 전략 정리

## 핵심 요약

- Theme Provider와 Auth Provider를 분리하면 사용자 갱신이 색상만 읽는 소비자를 다시 렌더링하지 않는다.
- 서로 의존하는 Provider 순서를 암묵적으로 만들면 단독 렌더 테스트에서 내부 Context가 undefined가 된다.
- 값별 소비 컴포넌트, 변경 빈도, 필요한 범위를 표로 만든 뒤 함께 움직이지 않는 그룹만 분리한다.

## 개념 설명

React Context Provider 분리 전략은 변경 빈도와 소비 범위가 다른 값을 별도 provider로 나눠 렌더링 전파를 줄이는 방법이다.

theme처럼 드물게 바뀌는 값과 auth user처럼 자주 바뀌는 값을 같은 context에 넣으면 모든 소비자가 함께 갱신된다.

## 예시

```tsx
<ThemeProvider>
  <AuthProvider>
    <App />
  </AuthProvider>
</ThemeProvider>
```

관심사가 다른 provider를 분리하면 변경이 필요한 subtree만 갱신하도록 조정할 수 있다.

## 면접 답변 예시

> 변경 빈도와 생명주기가 같은 값끼리 묶어 Context 업데이트 원인을 화면 도메인과 맞출 수 있다. 값 하나마다 Provider를 만들면 앱 root 구성과 mock setup이 깊어져 렌더 절감보다 유지 비용이 커진다. Profiler에서 Provider 변경 전후 소비자 render 수를 비교해 분리가 실제로 전파 범위를 줄였는지 확인한다.

## 장점

- 기능별 Provider를 subtree 가까이에 배치해 테스트가 필요한 상태와 명령만 작은 범위에서 주입한다.

## 단점

- 같은 Context Provider를 형제 subtree에 중복 배치하면 사용자가 하나의 전역 상태라고 기대한 값이 둘로 갈라진다.

## 주의사항 / 실무 팁

- 각 Context 기본값은 undefined로 두고 전용 hook에서 누락 Provider를 명확한 오류로 보고한다.
