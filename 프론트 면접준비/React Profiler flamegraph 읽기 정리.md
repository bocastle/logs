# React Profiler flamegraph 읽기 정리

## 핵심 요약

- Profiler flamegraph의 막대 폭으로 한 commit에서 render 시간이 많이 든 컴포넌트를 빠르게 찾는다.
- 개발 모드의 StrictMode 기록을 production 사용자 시간과 동일하게 해석하면 render 횟수와 비용을 과대평가한다.
- 재현할 interaction과 데이터 크기를 고정하고 여러 commit을 기록해 일관되게 비싼 경로를 찾는다.

## 개념 설명

React Profiler flamegraph는 commit마다 어떤 컴포넌트가 렌더링에 시간을 썼는지 시각적으로 보여주는 분석 화면이다.

넓은 막대는 render 비용이 크다는 뜻이고 실제 원인은 props 참조 변화, context 변경, 비싼 계산일 수 있어 상위 경로를 함께 본다.

## 예시

```text
Profiler 확인 순서:
commit duration -> 가장 비싼 component -> why did this render -> props/context 변화
```

막대가 큰 컴포넌트를 바로 memo로 감싸기보다 왜 렌더링됐는지 원인을 먼저 확인한다.

## 면접 답변 예시

> actual duration과 base duration을 비교해 memoization이 해당 interaction에서 절약한 작업량을 평가한다. 한 번의 빠른 trace만 보고 최적화하면 느린 기기와 큰 실제 데이터에서 반복되는 병목을 놓친다. 변경 전후의 같은 profiling build에서 commit 시간, render 수, 사용자 입력 지연을 비교한다.

## 장점

- Why did this render 정보와 props 변화를 함께 보면 비용의 출발점이 state, Context, 참조 변경 중 무엇인지 좁힌다.

## 단점

- 가장 넓은 막대만 memo로 감싸면 실제 원인인 상위 Context value 변경은 그대로 남는다.

## 주의사항 / 실무 팁

- 선택한 컴포넌트의 render reason을 확인한 뒤 props 생성자나 Provider까지 상위 호출 경로를 따라간다.
