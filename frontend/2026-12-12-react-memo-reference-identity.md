---
title: "React.memo와 참조 동일성: 실제로 전달되는 props"
date: 2026-12-12
category: frontend
tags: [react, memoization, javascript, rendering]
---

# DAY 04. React.memo와 참조 동일성

DAY 01 복습. React Compiler 비활성화, 최초 마운트 및 Strict Mode 추가 실행 제외, 개별 클릭마다 정상 렌더링이 완료되고 다른 state/context 변경이 없는 상황을 가정한다.

## 핵심 개념

- memo: 기본적으로 각 prop을 Object.is로 비교하여 부모 렌더링에 따른 자식 렌더링을 생략할 수 있다. 보장이 아닌 최적화다.
- useMemo: 의존성이 변경되지 않으면 계산 결과를 재사용할 수 있다.
- useCallback: 의존성이 변경되지 않으면 함수 참조를 재사용할 수 있다. 함수 실행 결과 캐싱이나 컴포넌트 렌더링 방지 자체가 목적은 아니다.
- 객체와 함수의 Object.is 비교는 참조 동일성에 따르며 문자열은 값으로 비교한다.
- 객체 Spread는 새 최상위 객체를 만드는 얕은 복사다. 중첩 객체까지 새로 복사하는 것은 아니다.

```tsx
import { memo, useMemo, useState } from 'react';

interface User {
  name: string;
}

const Child = memo(({ user }: { user: User }) => {
  console.log('Child 렌더링');
  return <div>{user.name}</div>;
});

const Parent = () => {
  const [count, setCount] = useState(0);
  const [name] = useState('Wendy');
  const user = useMemo(() => ({ name }), [name]);

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      <Child user={{ ...user }} />
    </>
  );
};
```

세 번의 개별 클릭에서 Parent와 Child 모두 일반적으로 세 번 렌더링한다. useMemo 객체 자체는 유지되지만 Spread로 새 props 객체를 만들어 전달하기 때문이다.

```mermaid
flowchart TD
  A["useMemo: 동일 객체 A"] --> B["첫 렌더링: Spread 객체 B"]
  A --> C["다음 렌더링: Spread 객체 C"]
  B --> D["memo: Object.is(B, C)"]
  C --> D
  D --> E["false: Child 렌더링"]
```

## 오개념

- name이 변경되지 않으므로 Spread를 사용해도 Child는 렌더링되지 않는다 → 최종 전달한 객체의 참조가 매번 다르다.
- 부모에서 user 객체를 매번 생성하면 무조건 useMemo가 필요하다 → Child가 받는 값이 동일한 문자열이면 memo는 렌더링을 생략할 수 있다.
- useCallback으로 함수 참조를 유지하면 memo가 없어도 자식은 렌더링되지 않는다 → 부모가 렌더링될 때 일반 자식 컴포넌트도 렌더링되는 기본 동작은 그대로다.

## 새로운 지식

### 실제 전달되는 props

```ts
const user = { name: 'Wendy' };
const userA = user;
const userB = { ...user };

console.log(Object.is(user, userA)); // true
console.log(Object.is(user, userB)); // false
console.log(Object.is(userA, userB)); // false
```

부모의 렌더링마다 user와 중첩 address 객체가 새로 생성된다고 가정한다.

| 전달 방식 | 비교 대상 | memo 결과 |
| --- | --- | --- |
| user={user} | 객체 참조 | 참조 변경 시 렌더링 |
| user={{ ...user }} | 새로운 객체 참조 | 렌더링 |
| name={user.name} | 문자열 | 값이 같으면 생략 가능 |
| address={user.address} | 중첩 객체 참조 | 새로 생성되면 렌더링 |
| city={user.address.city} | 문자열 | 값이 같으면 생략 가능 |

```mermaid
flowchart TD
  A["Parent: 새 user 객체"] --> B["객체 전체 또는 새 address 전달"]
  A --> C["동일한 name 또는 city 문자열 전달"]
  B --> D["Object.is: false"]
  C --> E["Object.is: true"]
  D --> F["memo Child 렌더링"]
  E --> G["memo Child 렌더링 생략 가능"]
```

사용자는 "아 컴포넘트에 전달하는 형태가 중요한거구나"라고 이해를 재확인했다.

### 학습 중 내가 물어본 질문

**Q. Child에 렌더링되어야 할 데이터가 있으면 React.memo를 쓰면 안 되는 거야?**

아니다. memo는 화면을 고정하는 기능이 아니라 부모 렌더링에서 props가 동일할 때 불필요한 렌더링을 생략할 수 있는 최적화다. props가 달라지거나 자신의 state 또는 구독하는 context가 변경되면 정상적으로 렌더링한다. 객체를 직접 변경하여 동일한 참조를 전달하면 변경을 놓칠 수 있으므로 불변성을 지켜야 한다. 사용자 정의 비교 함수도 실제 변경을 올바르게 판단해야 한다.

```tsx
const Child = memo(({ name }: { name: string }) => {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <button onClick={() => setIsOpen(prev => !prev)}>
      {name}: {isOpen ? '열림' : '닫힘'}
    </button>
  );
});
```

name이 동일하더라도 버튼 클릭으로 isOpen이 변경되면 Child는 렌더링한다. 사용자는 이 확인 질문에 정확히 답했다.

```mermaid
flowchart TD
  A["memo Child 업데이트"] --> B["부모 렌더링"]
  A --> C["자신의 state 변경"]
  A --> D["구독 context 변경"]
  B --> E{"props 동일?"}
  E -->|예| F["렌더링 생략 가능"]
  E -->|아니오| G["정상 렌더링"]
  C --> G
  D --> G
```

props가 자주 바뀌거나 렌더링 비용이 낮다면 memo의 효용이 작을 수 있다. 적용 여부는 실제 성능과 유지보수 비용을 고려해 결정한다. [React 공식 문서: state 업데이트](https://react.dev/reference/react/memo#updating-a-memoized-component-using-state), [context 업데이트](https://react.dev/reference/react/memo#updating-a-memoized-component-using-a-context).

## 실무 적용

```tsx
import { memo, useCallback, useState } from 'react';

const Child = memo(({ onClick }: { onClick: () => void }) => (
  <button onClick={onClick}>확인</button>
));

const Parent = () => {
  const [count, setCount] = useState(0);
  const handleClick = useCallback(() => {
    console.log('클릭');
  }, []);

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      <Child onClick={handleClick} />
    </>
  );
};
```

| memo | useCallback | 일반적인 Child 렌더링 |
| --- | --- | --- |
| 없음 | 없음 | 발생 |
| 없음 | 있음 | 발생 |
| 있음 | 없음 | 함수 참조 변경으로 발생 |
| 있음 | 있음 | 동일 props라면 생략 가능 |

```mermaid
flowchart TD
  A["Parent 렌더링"] --> B{"Child memo 적용?"}
  B -->|아니오| C["Child 렌더링"]
  B -->|예| D{"각 prop이 Object.is로 동일?"}
  D -->|아니오| C
  D -->|예| E["렌더링 생략 가능"]
```

useCallback의 의존성은 실제 참조하는 반응형 값을 포함해야 한다. 의존성을 무작정 제거하면 stale closure 문제가 생길 수 있다. state/context 자체의 변경도 memo로 막을 수 없다. 렌더링 함수 실행과 실제 DOM 변경은 별개다.

필요한 props만 전달하고 React Profiler로 렌더링 비용과 빈도를 측정한 후 수동 메모이제이션을 적용한다. React Compiler가 활성화된 환경에서는 판단이 달라질 수 있다. 메모이제이션은 의미적 정확성 보장이 아니다.

## 면접 답변

React.memo는 각 props를 기본적으로 Object.is로 비교하여 부모 렌더링에 따른 자식 렌더링을 줄이는 기능이고, useMemo는 계산 결과를, useCallback은 함수 참조를 캐싱합니다. 객체와 함수는 참조 동일성이 중요하며, useMemo로 캐싱한 객체라도 Spread로 다시 생성해 전달하면 memo의 효과가 사라질 수 있습니다. 반면 필요한 문자열만 전달하면 부모 객체가 새로 생성되더라도 memo가 렌더링을 생략할 수 있습니다. useCallback 자체는 자식 컴포넌트의 렌더링을 막지 않습니다. 실무에서는 props 구조를 먼저 개선하고 Profiler로 측정하여 필요한 최적화만 적용하겠습니다.

## 추가 학습

- memo 없이 useCallback만 적용한 경우의 실행 결과를 다시 예측한다.
- 원시값과 중첩 객체를 전달하는 사례를 비교한다.
- useCallback 의존성과 stale closure, React Compiler 적용 시 차이를 후속 학습한다.

별도 필수 과제가 아니라 이후 복습 후보이다.

## 출처

- [React — memo](https://react.dev/reference/react/memo)
- [React — Minimizing props changes](https://react.dev/reference/react/memo#minimizing-props-changes)
- [React — useMemo](https://react.dev/reference/react/useMemo)
- [React — useCallback](https://react.dev/reference/react/useCallback)
- [MDN — Object.is](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is)
- [MDN — Spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)

예제는 개념 설명용이며 실제 React 실행 및 Profiler 측정은 수행하지 않았다.

## 실제 답변에 근거한 이해도 평가

| 항목 | 평가 | 실제 답변 근거 |
| --- | --- | --- |
| 객체 참조 비교 | 이해 | Object.is 세 문제 모두 정답: true, false, false |
| Spread와 memo 조합 | 복습 필요 | 최초 질문에서 Parent 3회, Child 0회로 응답 |
| 원시값 props 설계 | 이해 개선 | 처음 useMemo 필요라고 오답, 이후 실제 전달 형태가 중요하다고 재확인 |
| 중첩 객체 전달 | 확인 미완료 | 해당 문제의 A/B 직접 답변은 없음 |
| 함수 참조 비교 | 정답 확인 | 매 렌더링 생성하는 함수 props는 memo Child를 렌더링시킨다고 답변 |
| useCallback과 memo 역할 분리 | 복습 필요 | memo 없이 useCallback만 적용해도 자식이 렌더링되지 않는다고 답변 |

| memo와 자신의 state 변경 | 정답 확인 | 직접 질문 후 isOpen 변경 시 렌더링된다고 정확히 답변 |

보충 학습에서 자신의 state 변경은 memo로 막히지 않음을 확인했다. 다만 memo 없이 useCallback만 적용한 경우의 오개념 교정 여부는 별도로 확인하지 못했으므로 다음 복습에 반영한다.
