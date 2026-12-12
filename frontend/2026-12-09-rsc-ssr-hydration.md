---
title: "RSC, SSR, Hydration과 use client 경계"
date: 2026-12-09
category: frontend
tags: [react, nextjs, rsc, hydration]
---

# DAY 03. RSC, SSR, Hydration

학습 환경: Next.js 16 App Router / React 19.

## 핵심 개념

- RSC(React Server Components): 서버 환경에서 컴포넌트를 실행하고 렌더링 결과를 전달하는 방식. Server Component 구현 코드를 브라우저로 보내 실행할 필요가 없다.
- SSR(Server-Side Rendering): 서버에서 초기 HTML을 생성하는 방식. 요청 시 생성하는 동적 SSR과 빌드 시 사전 생성하는 정적 렌더링은 구별한다.
- Hydration: 서버에서 생성된 HTML에 React를 연결하여 상호작용을 가능하게 하는 과정.
- RSC Payload: Server Component 렌더링 결과, Client Component 참조 및 위치, 전달되는 props 등의 정보. HTML 자체와 다르다.
- use client: 모듈 의존성 그래프의 서버/클라이언트 경계를 정의하는 지시어.

RSC와 SSR은 대체 관계가 아니다. 초기 접속 시 Client Component도 서버 HTML 사전 렌더링에 참여할 수 있다.

```mermaid
flowchart TD
  A["Server Components"] --> B["RSC Payload"]
  B --> C["초기 HTML 생성"]
  D["Client Components"] --> C
  C --> E["브라우저: HTML 표시"]
  B --> F["React 트리 재구성"]
  G["Client JavaScript"] --> H["Hydration"]
  E --> H
  F --> H
  H --> I["상호작용 가능"]
```

```tsx
'use client';

import { useState } from 'react';

const Counter = () => {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      수량: {count}
    </button>
  );
};

export default Counter;
```

일반적인 최초 접속에서 해당 버튼의 HTML이 수신되어 표시되었지만 JS가 아직 로드되지 않았다면 수량 0은 보이고 React 클릭 이벤트는 동작하지 않는다. 이후 Hydration이 진행되면 상호작용할 수 있다.

| 구분 | Server Component | Client Component |
| --- | --- | --- |
| 서버 실행 | 가능 | 초기 HTML 생성 시 가능 |
| 브라우저에서 컴포넌트 실행 | 하지 않음 | 가능 |
| 초기 HTML 포함 | 가능 | 가능 |
| useState, useEffect | 불가 | 가능 |
| 브라우저 이벤트 핸들러 | 불가 | 가능 |

## 오개념

- 모든 Client Component 파일에 use client를 선언해야 한다 → Client 경계에서 직접 또는 간접 import하는 모듈은 별도 선언 없이 해당 클라이언트 그래프에 포함된다. 학습 중 처음에는 Child에도 선언해야 한다고 답했지만 마지막에는 올바르게 설명했다.
- Client Component는 브라우저에서만 렌더링된다 → 초기 HTML 사전 렌더링에도 참여할 수 있다.
- Client Component의 화면상 모든 자식은 Client Component가 된다 → 서버에서 생성한 JSX를 children으로 전달하는 경우 Server Component를 유지할 수 있다.

두 번째와 세 번째 항목은 함께 학습한 일반적 오개념이다. 최초 학습에서 사용자가 실제로 틀린 답변은 첫 번째 항목이며, 보충 학습에서는 RSC와 CSR 및 SSR의 성능상 이점을 혼동한 부분도 확인했다.

## 새로운 지식

### 모듈 그래프와 렌더링 트리

```mermaid
flowchart TD
  P["Page: Server"] -->|import| M
  P -->|import| S["Product: Server"]
  subgraph Client["Client module graph"]
    M["Modal: use client"] -->|import| C["CloseButton"]
  end
  S -.->|children으로 결과 전달| M
```

```tsx
// Page.tsx — Server Component
import Modal from './Modal';
import Product from './Product';

const Page = () => (
  <Modal>
    <Product />
  </Modal>
);

export default Page;
```

```tsx
// Modal.tsx — Client Component
'use client';

import { useState, type ReactNode } from 'react';

const Modal = ({ children }: { children: ReactNode }) => {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>열기</button>
      {isOpen && (
        <div>
          {children}
          <button onClick={() => setIsOpen(false)}>닫기</button>
        </div>
      )}
    </>
  );
};

export default Modal;
```

Product는 Page가 import하고 Modal에 JSX를 전달하므로 서버 컴포넌트로 유지된다. Modal이 Product를 직접 import하는 경우와 다르다. 모달을 여는 시점까지 서버의 Product 데이터 조회가 지연된다는 뜻은 아니다.

### 학습 중 내가 물어본 질문

보충 학습: 2026-12-12까지 이어진 대화 기준.

**Q. RSC는 빈 HTML 한 벌에서 브라우저가 페이지를 변경하는 것이고, SSR은 서버에서 그린 후 내려주고 Client Component를 브라우저에서 다시 그리는 방식 아닌가? 개발자 도구에서 초기 렌더링이 다르게 보이는 이유는?**

빈 HTML 셸에서 JavaScript로 페이지 콘텐츠를 만드는 방식은 일반적인 CSR 기반 SPA에 가깝다. RSC는 CSR의 다른 이름이 아니다. SSR은 HTML 생성 위치에 관한 개념이고 RSC는 컴포넌트 실행 환경과 구현 코드 전달 범위에 관한 개념이다. Next.js App Router는 RSC와 HTML 사전 렌더링을 함께 사용한다.

- Network → Document → Response: 최초 문서 응답 HTML을 확인한다.
- Elements: JavaScript 실행과 DOM 변경을 반영한 현재 DOM을 확인한다.
- 일반적인 CSR은 초기 HTML에 실제 콘텐츠가 없을 수 있으나, SSR은 초기 HTML에 콘텐츠를 포함할 수 있다.
- 정상적인 Hydration에서는 Client Component의 렌더링 로직을 브라우저에서도 실행하지만 기존 DOM을 재사용한다. 처음부터 DOM을 다시 만드는 것과 구분해야 한다.
- App Router에서 Link로 이동할 때는 일반적으로 새 HTML 문서 전체를 요청하지 않고 RSC Payload와 클라이언트 캐시를 이용해 필요한 화면을 갱신한다. RSC Payload는 초기 문서에 포함되어 전달될 수도 있으므로 반드시 별개의 네트워크 요청이라고 볼 수 없다.

```mermaid
flowchart LR
  subgraph CSR["일반 CSR"]
    A["HTML 셸 + 컴포넌트 JS"] --> B["브라우저에서 렌더링"]
  end
  subgraph SSR["기존 React SSR"]
    C["콘텐츠 HTML + 컴포넌트 JS"] --> D["HTML 표시 및 Hydration"]
  end
  subgraph RSC["RSC + SSR"]
    E["콘텐츠 HTML + RSC Payload + Client JS"] --> F["HTML 표시 및 Client Hydration"]
  end
```

### 보충 학습: 서버 전용 JavaScript의 전달 비용

ProductInfo와 ReviewList는 Server Component로, Counter는 Client Component로 구성한 예제에서 기존 React SSR은 일반적으로 세 컴포넌트의 구현 코드가 클라이언트 Hydration에 필요하다. RSC를 함께 사용하면 서버에서만 사용하는 ProductInfo와 ReviewList의 구현 코드 및 서버 전용 의존성을 클라이언트 번들에서 제외할 수 있다. Counter의 구현 코드와 필요한 React 런타임은 전달한다.

```mermaid
flowchart TD
  A["기존 React SSR"] --> B["초기 HTML"]
  A --> C["ProductInfo / ReviewList / Counter JS"]
  D["RSC + SSR"] --> E["초기 HTML"]
  D --> F["RSC Payload"]
  D --> G["Counter JS"]
  D -.-> H["서버 전용 구현 코드: 서버에만 유지"]
```

예시로 상품 정보 30KB, 리뷰 목록 50KB, 수량 선택 20KB라면 컴포넌트 구현 코드만 비교했을 때 100KB에서 20KB로 줄어드는 상황을 생각할 수 있다. 이는 가상의 용량이며 실제 번들 측정값이 아니다. HTML, RSC Payload, 공통 런타임, 압축 및 공유 의존성을 제외한 설명이다. RSC가 항상 성능 향상을 보장하지는 않으며 서버 처리 시간과 Payload 크기도 고려한다.

사용자는 처음에 RSC의 이점을 서버에서 미리 처리하거나 JS를 먼저 다운로드하는 것이라고 설명했으나, SSR과 RSC의 차이를 다시 비교한 뒤 서버에서만 사용하는 100KB 라이브러리를 브라우저에 다운로드하지 않아도 된다는 선택지에 정확히 답했다.

## 실무 적용

상품 상세 페이지 분리 실습에서 사용자는 상품 이미지, 설명, 가격, 리뷰 목록을 Server로, 수량 선택, 장바구니 담기, 리뷰 작성을 Client로 선택했다. 이유: 브라우저 상태 또는 이벤트가 필요한 영역은 Client, 서버 데이터를 그대로 그리는 영역은 Server.

추가로 상태 의존성을 고려한다. 단가는 Server에서 조회해 전달할 수 있지만, 수량에 따라 변경되는 총 가격은 클라이언트 상태에서 파생한다.

```mermaid
flowchart TD
  P["ProductPage: Server"] --> I["ProductInfo: 이미지, 설명, 단가"]
  P --> R["ReviewList: Server"]
  P --> F["ReviewForm: Client"]
  P --> S["PurchaseSection: use client"]
  subgraph Purchase["수량 상태 공유"]
    S --> Q["Quantity"]
    S --> T["TotalPrice"]
    S --> C["CartButton"]
  end
```

PurchaseSection에서 세 모듈을 직접 import하므로 각각에 use client를 추가할 필요가 없다. 클라이언트 상태에 의존하는 총 가격까지 동일 경계에서 관리할 수 있다.

- 서버 데이터 조회, 비밀 값 접근은 서버에서 처리하고 비밀 값을 props로 노출하지 않는다.
- 상태, 브라우저 이벤트 및 브라우저 API 사용은 Client Component에서 처리한다. 다만 초기 서버 렌더링 중 window/localStorage 접근이 안전한 것은 아니므로 실행 시점을 고려한다.
- 클라이언트 경계를 좁히면 불필요한 JS를 줄일 수 있지만 상태 공유, 응집도, 유지보수 비용도 고려한다.
- 실제 결제 가격과 권한 검증은 서버에서 수행한다.

## 면접 답변

RSC와 SSR은 서로 다른 개념입니다. RSC는 컴포넌트 실행 환경과 서버·클라이언트 간 코드 분리에 관한 개념이고, SSR은 서버에서 초기 HTML을 생성하는 렌더링 방식입니다.

따라서 use client를 선언하더라도 SSR이 비활성화되는 것은 아닙니다. Next.js App Router에서는 Client Component도 최초 접속 시 HTML 생성에 참여할 수 있고, 이후 브라우저에서 Hydration을 통해 상호작용할 수 있습니다.

use client는 모듈 경계를 정의하기 때문에 해당 모듈에서 import하는 컴포넌트마다 별도로 선언할 필요는 없습니다. 실무에서는 서버 데이터 조회와 단순 표시 영역을 Server Component로 우선 고려하고 상태 관리, 이벤트 및 클라이언트 상태 의존 영역을 Client Component로 분리하겠습니다. 번들 크기뿐 아니라 상태 공유 및 유지보수성도 함께 고려하겠습니다.

RSC를 사용하는 추가 이유는 서버 전용 컴포넌트와 라이브러리의 구현 코드를 브라우저로 보내지 않아 JavaScript 다운로드, 파싱 및 실행 비용을 줄일 수 있기 때문입니다. SSR의 초기 HTML 생성 이점과 구별해야 합니다.

## 추가 학습

추가 필수 과제가 아닌 후속 학습 후보:
- RSC와 SSR의 차이를 자신의 말로 설명하는 복습
- Hydration Mismatch
- Streaming SSR / Suspense
- Server Actions
- RSC Payload와 클라이언트 페이지 이동

## 출처

- [Next.js — Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [React — Server Components](https://react.dev/reference/rsc/server-components)
- [React — use client](https://ko.react.dev/reference/rsc/use-client)
- [React — hydrateRoot](https://ko.react.dev/reference/react-dom/client/hydrateRoot)

Next.js App Router와 React 19 환경의 개념을 공식 문서 기준으로 정리했다. Pages Router와 구별한다. 예제의 실제 빌드 및 실행 테스트는 수행하지 않았다.

## 실제 답변에 근거한 이해도 평가

| 항목 | 평가 | 근거 |
| --- | --- | --- |
| 초기 HTML과 상호작용 | 정답 선택, 설명은 복습 필요 | 버튼이 보이지만 수량이 증가하지 않는 B 선택, 이유 설명은 어려움 |
| Server Component의 useState 제한 | 정답 선택 | use client 없는 Counter는 오류가 발생한다고 응답 |
| use client의 적용 범위 | 오개념 교정 | 처음 Child에도 선언 필요라고 답했지만 최종 문제에서 PurchaseSection이 세 모듈을 직접 import하므로 추가 선언 불필요라고 설명 |
| children 교차 구성 | 정답 선택 | Product는 Server Component로 유지된다고 응답 |
| 실무 분리 | 잘 이해함 | 일곱 영역을 적절히 분리하고 브라우저 상태 및 이벤트와 서버 데이터 표시를 기준으로 설명 |
| RSC와 SSR 차이 직접 설명 | 복습 필요 | 보충 학습에서 SSR과 RSC의 성능상 이점을 혼동한 서술형 답변이 있었음 |
| RSC와 CSR 구분 및 SSR 공존 | 개념 이해 개선 | RSC와 SSR을 함께 사용하면 콘텐츠가 포함된 HTML이 전달된다는 선택지에 정답 |
| 서버 전용 코드 전달 생략 | 정답 확인 | Counter만 구현 코드가 필요하다고 선택했고, 서버 전용 라이브러리는 브라우저 다운로드가 불필요하다고 최종 응답 |

보충 학습 완료. 선택형 이해도는 개선되었으나 면접용 서술형 설명은 후속 복습에서 재확인한다. 최초 학습일인 12월 9일 파일을 유지하고 12월 12일 보충 내용을 추가했다.
