# React Server Component에서 데이터 경계를 설계하는 기준 정리

## 핵심 요약

- 데이터 접근과 정적 렌더링은 Server Component에 두고, 상태·이벤트·브라우저 API가 필요한 최소 영역만 Client Component로 만든다.
- 경계를 넘기는 props는 직렬화 가능한 최소 데이터여야 한다. DB 모델 전체를 그대로 전달하지 않는다.
- 페이지를 서버와 클라이언트로 반씩 나누기보다 실제 상호작용 지점에 작은 client island를 두는 것이 출발점이다.

## 개념 설명

React Server Component는 서버에서 실행되어 결과를 RSC payload로 클라이언트에 전달한다. 서버 전용 모듈과 데이터 저장소에 직접 접근할 수 있고, 컴포넌트 코드 자체는 클라이언트 JavaScript 번들에 포함되지 않는다. 반면 `useState`, 이벤트 핸들러, `window` 같은 브라우저 API는 Client Component의 책임이다.

경계를 정할 때는 세 가지를 묻는다. 이 로직이 비밀 정보나 서버 자원에 접근하는가, 사용자의 즉시 상호작용이 필요한가, 경계를 넘길 값이 안정적으로 직렬화되는가이다. 상위 컴포넌트에 무심코 `'use client'`를 붙이면 그 아래 모듈 그래프가 클라이언트 번들로 들어갈 수 있으므로 가능한 한 잎에 가까운 곳에 둔다.

## 예시

```tsx
// ProductPage.tsx - Server Component
export default async function ProductPage({ id }: { id: string }) {
  const product = await getProduct(id);

  return (
    <main>
      <ProductSummary name={product.name} price={product.price} />
      <AddToCartButton productId={product.id} />
    </main>
  );
}

// AddToCartButton.tsx - Client Component
'use client';

export function AddToCartButton({ productId }: { productId: string }) {
  return <button onClick={() => addToCart(productId)}>장바구니에 담기</button>;
}
```

상품 조회와 표시는 서버에서 끝내고 클릭 상태가 필요한 버튼만 클라이언트로 보낸다. `product` 객체 전체 대신 버튼에 필요한 `productId`만 전달하므로 직렬화 계약과 변경 범위도 작아진다.

## 면접에서 어떻게 말하면 좋을까?

“서버 컴포넌트가 더 빠르다”라고 단정하기보다 경계를 정하는 질문을 순서대로 말한다. 서버 자원 접근, 사용자 상호작용, 전달 데이터 크기와 직렬화 가능성을 짚고, 로딩과 오류 경계까지 같은 단위로 배치한다고 설명하면 좋다.

## 면접 답변 예시

> 저는 기본적으로 데이터 조회와 정적 표시는 Server Component에 둡니다. 클릭이나 로컬 상태, 브라우저 API가 필요한 부분에서만 Client Component 경계를 만들고요. 경계를 넘길 때는 DB 객체 전체가 아니라 화면에 필요한 직렬화 가능한 값만 전달합니다. 또 데이터 조회가 직렬로 이어져 waterfall이 생기지 않는지, 해당 영역만 독립적으로 로딩과 오류를 처리할 수 있는지도 함께 보겠습니다.

## 장점

- 서버 전용 데이터 접근 코드를 브라우저에 보내지 않고 클라이언트 JavaScript를 줄일 수 있다.
- 상호작용 영역이 작아져 클라이언트 상태와 hydration 범위를 이해하기 쉽다.
- 화면 가까이에서 데이터를 읽으면 중간 계층의 불필요한 props 전달을 줄일 수 있다.

## 단점

- 서버와 클라이언트 실행 환경이 나뉘어 로그와 오류 위치를 처음에는 헷갈리기 쉽다.
- 경계를 지나치게 잘게 나누면 파일과 전달 props가 많아져 흐름 파악이 어려워진다.
- 서버 렌더링이 늘면 서버 계산량과 데이터 소스 지연이 TTFB에 직접 영향을 줄 수 있다.

## 주의사항 / 실무 팁

- `'use client'`는 해당 파일만이 아니라 그 파일이 가져오는 모듈의 실행 위치에도 영향을 주므로 의존성을 확인한다.
- 일반 콜백, 클래스 인스턴스, DB 연결 객체처럼 Client Component props로 지원되지 않는 값을 넘기지 않는다. 다만 `'use server'`로 정의한 Server Function 참조는 React가 지원하므로 일반 함수와 구분한다.
- 캐시와 재검증 정책은 경계 설계와 별개가 아니다. 데이터 신선도 요구를 먼저 정하고 프레임워크의 캐시 동작을 확인한다.
