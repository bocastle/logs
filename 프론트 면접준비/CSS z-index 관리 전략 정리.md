# CSS z-index 관리 전략 정리

## 핵심 요약

- 모달, 토스트, 드롭다운 겹침 순서를 예측 가능하게 만든다.
- 새 stacking context 안에서는 큰 z-index도 바깥 요소 위로 못 올라올 수 있다.
- layer 토큰 이름과 용도를 문서화한다.

## 개념 설명

`z-index` 관리 전략은 숫자 경쟁이 아니라 stacking context와 layer 토큰을 기준으로 겹침 순서를 설계하는 일이다.

`position`, `transform`, `opacity`, `isolation` 등은 새 stacking context를 만들 수 있어, 서로 다른 context의 `z-index` 숫자는 직접 비교되지 않는다.

## 예시

```css
:root { --layer-modal: 1000; --layer-toast: 1100; }
.modal { position: fixed; z-index: var(--layer-modal); }
```

`z-index` 숫자를 layer 토큰으로 관리하되, 조상 stacking context가 있는지 함께 확인하는 예다.

## 면접 답변 예시

> 디자인 시스템 layer 이름과 코드 값을 연결한다. top layer를 쓰는 dialog, popover와 직접 비교하면 오해가 생긴다. dialog와 popover처럼 top layer API를 쓸 수 있는 UI는 우선 검토한다.

## 장점

- 임의의 큰 숫자 경쟁을 줄인다.

## 단점

- 컴포넌트별 임의 숫자가 쌓이면 회귀가 잦아진다.

## 주의사항 / 실무 팁

- 겹침 버그는 조상 stacking context부터 확인한다.
