## 1. 배경

현재 우리 예매 시스템의 `ReservationProvider`가 너무 비대해졌습니다. 공연장 정보(정적)와 선택된 좌석(동적) 정보가 한곳에 섞여 있다 보니, **좌석 하나만 클릭해도 무거운 공연장 맵 전체가 리렌더링되는 문제**가 있습니다.

- **성능 이슈:** 좌석 선택 액션이 정적인 데이터까지 건드리면서 불필요한 연산이 계속 발생함.
- **Next.js 효율:** 최상위 Provider 때문에 하위 컴포넌트들이 불필요하게 `use client` 영향을 받음.
- **라이브러리 도입에 대한 회의:** Zustand나 Redux를 도입하면 편하겠지만, 단순 UI 상태 관리를 위해 외부 라이브러리를 추가하는 것은 현재 프로젝트 규모에서 **오버 엔지니어링**이라 판단했습니다.

---

## 2. 결정

외부 라이브러리 없이 **React Context API를 세분화**하고, **Next.js의 합성 패턴(Composition Pattern)** 과 **React Compiler** 의 이점을 결합하여 아키텍처를 재설계하기로 했습니다.

### 2.1. 핵심 구조: 3-Layer Split Context

데이터의 변경 빈도와 성격에 따라 계층을 세 가지로 엄격하게 분리합니다.

| **계층 (Layer)** | **역할 및 특징** | **주요 구독 컴포넌트** |
| --- | --- | --- |
| **1. Static Data** | 서버 데이터 보관 (공연장 정보, 등급). 초기 로딩 후 불변. | `StageMap`(배경), `GradeInfo` |
| **2. Dynamic State** | 클라이언트 상태 (선택 좌석, 구역). 유저 액션에 따라 빈번하게 변경. | `PriceSummary`, `SelectedCount` |
| **3. Static Dispatch** | 액션 함수 보관 (핸들러). 함수 자체는 불변 유지. | `SeatButton`, `Sidebar` |

### 2.2. Next.js 최적화: 합성 패턴 (Composition)

Provider 내부에서 상태를 관리하더라도 하위 트리가 모두 Client Component로 전환되는 것을 방지하기 위해 `children` prop을 적극 활용합니다.

```tsx
 // Client Component ('use client')
export const ReservationRootProvider = ({ children, initialData }) => {
  // ...상태 및 핸들러 로직 (React Compiler가 자동 최적화)
  return (
    <StaticDataProvider value={initialData}>
       <DynamicStateProvider>
          <DispatchProvider>
             {/* children으로 주입된 Server Component는 서버 렌더링 상태를 유지함 */}
             {children}
          </DispatchProvider>
       </DynamicStateProvider>
    </StaticDataProvider>
  );
};

```
---

## 3. 결정에 대한 이유

### 3.1. React Compiler와의 시너지

현재 우리 프로젝트에는 React Compiler가 적용되어 있습니다.

- **자동 최적화:** 과거에는 Context 분리 후에도 `useMemo`, `useCallback`으로 일일이 감싸야 했으나, 이제 컴파일러가 이를 자동으로 수행합니다.
- **구조적 집중:** 우리는 **"Context를 논리적으로 쪼개는 구조"** 에만 집중하면, 컴파일러가 변경 전파 범위를 파악해 불필요한 리렌더링을 알아서 차단해 줍니다.

### 3.2. 전역 상태 라이브러리의 불필요성

- 현재 예매 상태의 경우 전역 상태라 보기는 어려우며 예매 페이지 내에서만 사용됩니다. 이는 꼭 다른 전역상태 라이브러리를 사용하지 않고 Context API만으로도 충분히 관리가 가능하다고 생각했습니다. 또한  불필요한 의존성을 줄이고 React 본연의 기능에 집중하고 싶었습니다.

### 3.3. Next.js App Router와의 호환성

- 합성(Composition) 패턴을 통해 Provider 하위에 Server Component를 둠으로써, **"상태는 공유하되 렌더링 주체는 서버"** 라는 Next.js의 핵심 이점을 유지할 수 있습니다.

---

## 4. 기대 효과

- **장점 (Pros):** 라이브러리 의존성 제거(Bundle Size 감소), 필요한 컴포넌트만 업데이트되는 정밀한 성능 확보, 메인 UI를 Server Component로 유지하여 초기 로딩(FCP) 최적화.
- **고려 사항 (Cons):** Provider 중첩으로 코드가 깊어질 수 있으나, `ReservationProvider`와 같은 통합 래퍼를 통해 사용하는 쪽에서는 깔끔하게 관리 가능함.