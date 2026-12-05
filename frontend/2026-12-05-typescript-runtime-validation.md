---
title: "TypeScript 타입 안전성과 API 응답의 런타임 검증"
date: 2026-12-05
category: frontend
tags: [typescript, zod, runtime-validation, tanstack-query]
---

# DAY 02. TypeScript 타입 안전성과 API 응답

학습일: 2026-12-05 (KST). 12월 2일 미완료 주제를 이어서 학습했다.

## 핵심 개념

TypeScript는 정적 타입 검사기다. 타입 표기와 인터페이스, 타입 단언은 JavaScript 변환 과정에서 제거되며 실제 API 응답을 자동으로 검증하지 않는다.

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

const fetchUser = async (): Promise<User> => {
  const response = await fetch('/api/user');
  const data: User = await response.json();
  return data;
};
```

실제 응답:

```json
{ "id": 1, "name": null, "email": "user@example.com" }
```

`user.name.toUpperCase()`에서 TypeError가 발생한다. 표준 DOM 선언에서 Response.json()의 반환 타입은 Promise<any>이므로 strict 모드라도 User에 바로 할당할 수 있다. 직접 객체 리터럴에 null을 할당하면 strictNullChecks가 오류를 감지하지만, API의 실제 응답은 컴파일러가 알 수 없다.

```mermaid
flowchart TD
  A["TypeScript 소스"] --> B["Compile time: 정적 타입 검사"]
  B --> C["타입 정보 제거 / JavaScript 변환"]
  C --> D["Runtime: API 응답 수신"]
  D --> E["실제 값 사용"]
  E --> F["런타임 검증이 없으면 오류 가능"]
```

| 개념 | 역할 |
| --- | --- |
| any | 타입 검사를 우회할 수 있음 |
| unknown | 모든 값을 받을 수 있지만 타입 확인 전 사용 제한 |
| Type Narrowing | 조건을 분석해 타입 범위를 좁힘 |
| Type Assertion | 개발자가 알고 있는 타입 정보를 컴파일러에 전달 |
| Runtime Validation | 실행 중 실제 값의 구조와 타입 검사 |

```ts
const printName = (name: unknown) => {
  if (typeof name === 'string') {
    console.log(name.toUpperCase());
  }
};
```

## 오개념

- API 응답에 User 타입을 지정하면 실제 응답도 검사된다 → 타입 선언은 런타임 검증이 아니다.
- unknown 데이터를 User 변수에 바로 할당할 수 있다 → 컴파일 타임 오류가 발생한다.
- unknown으로 받은 데이터를 사용할 때 항상 런타임 오류가 발생한다 → 검증 없이 특정 타입으로 사용하려는 코드가 정적 검사에서 제한되는 것이다.
- as User를 사용해도 unknown의 할당 제한이 유지된다 → 이 사례에서는 타입 단언으로 정적 검사를 통과한다.
- 잘못된 타입 단언은 즉시 런타임 오류를 발생시킨다 → 실제 값은 그대로이며 지원하지 않는 연산을 실행할 때 오류가 발생할 수 있다.

```ts
const data: unknown = 123;
const value = data as string;

console.log(typeof value); // number
console.log(value.length); // undefined
console.log(value.toUpperCase()); // TypeError
```

반면 String(data)는 실제 값을 문자열 "123"으로 변환한다. 문자열 변환은 스키마 검증과 다르다.

## 새로운 지식

### unknown과 타입 단언

```ts
const data: unknown = await response.json();
// const user: User = data; // 컴파일 타임 오류
const user = data as User; // 타입 검사 통과, 실제 데이터 검증 없음
```

```mermaid
flowchart TD
  A["API 응답: unknown"] --> B{"사용 방식"}
  B --> C["User에 직접 할당"]
  C --> D["컴파일 오류"]
  B --> E["as User"]
  E --> F["컴파일 통과 / 실제 값 그대로"]
  B --> G["런타임 검증"]
  G --> H{"스키마 일치?"}
  H -->|예| I["검증된 User"]
  H -->|아니오| J["오류 처리"]
```

### 학습 중 내가 물어본 질문

**Q. 근데 응답받을 땐 타입 검사 안 한다며?**

맞다. unknown은 응답을 검증하지 않는다. TypeScript는 타입이 확인되지 않은 값을 사용하는 코드를 컴파일 시점에 제한한다. typeof와 instanceof 같은 JavaScript 조건문은 실행 시 실제 값을 검사한다.

**Q. data 변수에 response data는 받아지지만 밑에서 사용할 때 에러가 난다는 거지?**

그렇다. 단, unknown을 User에 바로 할당하는 예제의 오류는 컴파일 타임 오류다. 실제 응답이 올바른 User여도 검사 없이 직접 할당할 수 없다.

**Q. 타입 단언을 활용해서 이 타입으로 들어올 거라고 단언했지만 실제론 다른 타입으로 들어올 수 있다는 거지? 왜 사용하는 거야? 코드를 읽는 사람에게 타입 변환을 요구하는 건가?**

타입 단언은 변환 요청이 아니라 컴파일러에 타입 정보를 전달하는 문법이다. 개발자가 실행 환경을 더 잘 알고 있을 때 제한적으로 사용한다.

```ts
const input = document.getElementById('email') as HTMLInputElement;
console.log(input.value);
```

실제 DOM이 div라면 일반적으로 undefined가 출력되고, 요소가 없다면 null의 속성 접근 오류가 발생한다. 더 안전하게는 다음과 같이 확인한다.

```ts
const element = document.getElementById('email');

if (element instanceof HTMLInputElement) {
  console.log(element.value);
}
```

**Q. 모든 값을 다 있는지 확인하는 건 비효율적이지 않나? 백엔드와 운영 데이터에 name이 null인 경우가 있는지 확인하고, 허용한다면 OpenAPI/Swagger 문서를 수정해야 하지 않을까?**

각 컴포넌트에서 동일한 검증을 반복하면 중복과 누락 가능성이 커진다. API 경계에서 필요한 스키마를 한 번 검증하고 재사용하는 구조가 적절하다. 데이터 크기, 장애 영향도, 신뢰도, 검증 비용에 따라 적용 범위를 정한다. null이 정상 정책이면 백엔드와 협의해 OpenAPI 명세와 프론트 타입을 수정하고 UI 처리 정책을 결정한다. 계약 위반이면 백엔드 오류를 수정한다. 명세 자체 또는 타입 자동 생성만으로 런타임 검증이 보장되지는 않는다.

**Q. API 호출 함수 다음에서 Zod를 사용해서 타입 검증을 하는 건 어떨까?**

API 호출 함수 내부에서 응답 파싱 직후 검증하고 성공한 결과만 반환하는 구조가 적절하다. TanStack Query의 queryFn이 실패하면 잘못된 응답을 정상 데이터로 캐싱하지 않는다. 기존 정상 캐시가 자동 삭제되는 것은 아니다. select는 캐싱된 데이터를 변환하는 역할이므로 API 계약 검증은 queryFn 쪽이 적합하다.

## 실무 적용

### API 경계에서 검증

```mermaid
flowchart TD
  A["Backend JSON"] --> B["fetchUser: HTTP 상태 확인"]
  B --> C["response.json(): unknown"]
  C --> D["Zod UserSchema.parse"]
  D -->|성공| E["TanStack Query: 정상 캐시"]
  E --> F["Profile / Header / UserCard"]
  D -->|실패| G["ZodError"]
  G --> H["Query 오류 처리"]
```

```ts
import { z } from 'zod';
import { useQuery } from '@tanstack/react-query';

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string(),
});

type User = z.infer<typeof UserSchema>;

const fetchUser = async (): Promise<User> => {
  const response = await fetch('/api/user');

  if (!response.ok) {
    throw new Error('사용자 정보 조회 실패');
  }

  const data: unknown = await response.json();
  return UserSchema.parse(data);
};

const useUser = () => useQuery({
  queryKey: ['user'],
  queryFn: fetchUser,
});
```

parse는 스키마 위반 시 ZodError를 던진다. safeParse는 성공 여부를 포함하는 결과를 반환한다. z.infer로 스키마에서 정적 타입을 추론할 수 있다.

| 장점 | 비용 및 고려 사항 |
| --- | --- |
| 런타임 타입 안전성 확보 | 검증 연산 및 번들 비용 |
| 타입과 검증 규칙 통합 | 라이브러리 의존성 |
| 컴포넌트 중복 검증 감소 | OpenAPI와 스키마 동기화 |
| 계약 위반 조기 발견 | 오류 처리 및 재시도 정책 |

스키마 위반은 일시적인 네트워크 오류와 성격이 다르므로 재시도 정책을 구분하는 것을 고려한다.

### null이 정상적인 API 계약인 경우

```ts
const UserSchema = z.object({
  id: z.number(),
  name: z.string().nullable(),
  email: z.string(),
});

type User = z.infer<typeof UserSchema>;
```

```tsx
const UserProfile = ({ user }: { user: User }) => (
  <div>{user.name?.toUpperCase() ?? '이름 미등록'}</div>
);
```

'이름 미등록'은 예시 정책이다. nullable은 null을 허용하고, optional은 값의 생략/undefined를 허용하는 별개의 개념이다.

## 면접 답변

TypeScript는 컴파일 시점에 정적 타입 검사를 수행하며 JavaScript로 변환될 때 타입 정보가 제거되므로 실제 API 응답의 타입까지 보장하지는 않습니다.

외부 API 응답은 unknown으로 받아 Zod 같은 런타임 검증 라이브러리로 확인할 수 있습니다. 검증 로직은 각 컴포넌트보다는 API 호출 계층에 배치하여 중복을 줄이고, TanStack Query를 사용한다면 검증된 데이터만 정상적으로 캐싱되도록 구성하겠습니다.

모든 API에 무조건 적용하기보다는 데이터 중요도와 장애 영향도, 검증 비용을 고려하겠습니다. 실제 운영 데이터와 OpenAPI 명세가 불일치한다면 백엔드 개발자와 협의해 허용되는 데이터인지 확인하고 API 계약과 프론트엔드 타입을 일치시키겠습니다.

## 추가 학습

- 3일 후 타입 단언 이후 실제 실행 결과 예측 복습.
- parse와 safeParse의 선택 기준 및 검증 오류 재시도 정책.
- OpenAPI 기반 타입/런타임 스키마 생성과 계약 테스트.
- 대규모 응답 검증 비용 측정.

## 출처

- [TypeScript: Erased Types](https://www.typescriptlang.org/docs/handbook/2/basic-types.html#erased-types)
- [TypeScript: unknown](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown)
- [TypeScript: Type Assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)
- [TypeScript: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [MDN: Response.json()](https://developer.mozilla.org/en-US/docs/Web/API/Response/json)
- [Zod: Basic Usage](https://zod.dev/basics)
- [TanStack Query: Query Functions](https://tanstack.com/query/latest/docs/framework/react/guides/query-functions)
- [TanStack Query: Render Optimizations](https://tanstack.com/query/latest/docs/framework/react/guides/render-optimizations)

## 실제 답변에 근거한 이해도 평가

| 항목 | 평가 | 근거 |
| --- | --- | --- |
| 오류 직접 원인 | 이해 | string 선언과 null 응답의 불일치 지적 |
| 컴파일/런타임, unknown | 개념 이해 개선 | 응답은 받아지지만 이후 사용이 제한된다고 재확인 |
| 타입 단언 원리 | 이해 개선 | 실제 다른 타입이 들어올 수 있다고 설명하고 사용 목적 질문 |
| 실행 결과 예측 | 복습 필요 | as User에서 컴파일 오류, typeof 예제에서 런타임 오류라고 답변; 마지막 A/B 예제에 대한 직접 답변은 없었음 |
| API 검증 위치 | 잘 이해함 | API 호출 직후 Zod 검증 제안 |
| API 계약과 비용 | 잘 이해함 | 운영 데이터 확인, OpenAPI 수정, 반복 검증 효율성 고려 |

학습 중 질문과 답변을 기반으로 정리했으며, 실행 결과 예측의 숙달은 아직 확인되지 않았다. 예제는 설명용으로 실제 프로젝트에서 실행하거나 벤치마크하지 않았다.
