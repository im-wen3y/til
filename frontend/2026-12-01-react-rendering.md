---
title: React 렌더링과 메모이제이션
date: 2026-12-01
category: frontend
tags: [react, rendering, memoization, react-compiler]
---

## 핵심 개념

- Trigger: 상태 업데이트 등으로 렌더링을 요청한다.
- Render Phase: 컴포넌트 함수를 호출하여 UI 결과를 계산하고 이전 결과와 재조정한다. 부모가 리렌더링되면 기본적으로 자식도 렌더링한다.
- Commit Phase: 필요한 변경 사항을 실제 DOM에 반영한다. 컴포넌트가 실행되더라도 결과가 같다면 기존 DOM을 유지할 수 있다.
- React.memo는 기본적으로 각 prop을 Object.is로 비교하여 불필요한 렌더링을 생략할 수 있다. 자체 state와 구독하는 Context 업데이트는 별개다.
- useMemo는 각 의존성을 Object.is로 비교하고 변경되지 않으면 일반적으로 캐싱한 계산 결과를 재사용한다. 캐시는 영구 보장이 아니다.

## 오개념

- 부모가 리렌더링된다고 자식이 무조건 실행되는 것은 아니다. memo 등의 최적화에 따라 생략될 수 있다.
- 내부 속성이 같은 새 객체는 참조가 다르므로 Object.is 결과가 false다.
- 빈 의존성 배열의 useMemo는 최초 생성된 결과를 일반적인 후속 렌더링에서 재사용한다는 표현이 정확하다.

## 새로운 지식

props의 구조 분해 할당은 컴포넌트 함수 내부의 접근 방식일 뿐이다. memo의 props 비교는 해당 함수 실행 전에 이루어진다.

```tsx
const user1 = { name: 'React' };
const user2 = { name: 'React' };

Object.is(user1, user2); // false
Object.is(user1.name, user2.name); // true
```

객체 대신 필요한 원시값만 전달하는 것도 참조 변경으로 인한 불필요한 리렌더링을 줄이는 방법이다. React Compiler는 자동 메모이제이션을 통해 수동 최적화의 필요성을 줄일 수 있다.

## 실무 적용

- 모든 컴포넌트와 객체에 일괄 메모이제이션을 적용하지 않는다.
- React DevTools Profiler로 실제 병목을 파악하고 렌더링 비용이 높은 영역에 선택적으로 적용한 뒤 전후 성능을 검증한다.
- React Compiler 도입 시 빌드 환경, 기존 코드 호환성 및 점진적 도입 비용을 검토한다.

## 면접 답변

모든 컴포넌트에 React.memo를 적용하고 모든 객체를 useMemo로 감싸는 방식에는 동의하지 않습니다. 리렌더링 자체가 반드시 성능 문제를 의미하는 것은 아니며, 메모이제이션에도 props 비교, 의존성 비교, 캐시 유지 등의 비용이 발생합니다. 무분별한 적용은 코드 복잡도와 유지보수 비용을 높일 수 있습니다.

React DevTools Profiler를 활용해 실제 성능 병목을 파악하고, 렌더링 비용이 높거나 동일한 props로 빈번하게 리렌더링되는 컴포넌트에 선택적으로 적용하겠습니다. 이후 최적화 전후 성능을 비교해 개선 효과를 검증하겠습니다.

장기적으로는 수동 메모이제이션 비용을 줄이기 위해 React Compiler 도입도 고려하되 기존 프로젝트의 호환성과 빌드 환경을 확인한 후 점진적으로 도입하겠습니다.

## 추가 학습

- React Profiler 사용 및 성능 측정 실습
- useCallback과 함수 참조 동일성
- React Compiler의 적용 범위 및 점진적 도입
- 3일 및 7일 복습: 새 객체 참조 비교와 memo의 동작 조건

## 출처

React 19 기준 공식 문서:

- https://react.dev/learn/render-and-commit
- https://react.dev/reference/react/memo
- https://react.dev/reference/react/useMemo
- https://react.dev/learn/passing-props-to-a-component
- https://react.dev/reference/react/Profiler
- https://react.dev/learn/react-compiler/introduction

## 실제 답변에 근거한 이해도 평가

- 부모 상태 변경 시 별도 최적화가 없는 자식도 렌더링되는 결과를 정확히 예측했다.
- 자식의 렌더링 결과가 같으면 기존 DOM을 재사용한다고 정확히 설명했다.
- props와 state가 없는 memo 컴포넌트의 렌더링 생략을 정확히 예측했다.
- 새 객체의 Object.is 비교 결과를 true라고 잘못 답했으나, 이후 빈 의존성 배열의 useMemo 예제에서 렌더링 생략을 정확히 예측했다. 새 객체 비교는 후속 복습이 필요하다.
- props 구조 분해 할당에 따른 렌더링 차이를 질문했다.
- 일괄적인 memo/useMemo 적용을 오버 엔지니어링으로 판단하고 React Compiler를 대안으로 직접 제시했다.
- Profiler를 통한 측정 및 Compiler 호환성 검토와 점진적 도입은 멘토가 보완한 내용으로, 학습자가 독립적으로 답한 내용은 아니다.

종합 평가: 렌더링과 DOM 변경의 구분 및 기술 선택 판단은 양호하다. 참조 동일성의 예외와 실무 성능 측정은 추가 확인을 권장한다.
