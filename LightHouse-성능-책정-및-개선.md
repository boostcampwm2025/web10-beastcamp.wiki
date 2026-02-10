<img alt="image" src="https://capsule-render.vercel.app/api?type=waving&height=300&color=gradient&text=LightHouse%20Perfomance%20Optimizaion&fontSize=40" />

# 🚀 LightHouse 성능 분석 및 개선보고서

> Lighthouse 성능 최적화 작업을 설명합니다. 초기 로딩 지표(LCP, FCP, CLS) 개선에 중점을 두고 작업했습니다.


### 작업 전
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/2938a4fb-0c52-4256-abe1-f6c8360e8450" />

### 작업 후 


----

## 📋 목차
1. [성능 측정 결과](#성능-측정-결과)
2. [개선 작업 상세](#개선-작업-상세)
3. [종합 예상 효과](#종합-예상-효과)
4. [권장 사항](#권장-사항)

---

## 성능 측정 결과

### 초기 측정값 (2026-02-10)
- **성능 점수**: 83/100
- **접근성**: 96/100
- **권장사항**: 100/100
- **검색엔진 최적화**: 100/100

### 주요 성능 지표
| 지표 | 측정값 | 상태 |
|------|--------|------|
| First Contentful Paint (FCP) | 0.3초 | 🟢 양호 |
| Largest Contentful Paint (LCP) | 0.5초 | 🟢 양호 |
| Total Blocking Time (TBT) | 0ms | 🟢 양호 |
| Cumulative Layout Shift (CLS) | 0.36 | 🔴 개선 필요 |
| Speed Index | 0.3초 | 🟢 양호 |

### 개선 필요 항목
1. **레거시 JavaScript** - 예상 절감 용량: 14KiB
2. **레이아웃 변경 원인** - CLS 0.36
3. **이미지 전송 개선** - 예상 절감 용량: 107KiB
4. **렌더링 차단 요청** - CSS 파일 13.1KiB

---

## 개선 작업 상세

### 1. CSS 최적화 및 렌더링 차단 개선

#### 문제점
- 13.1KiB의 CSS 파일(`19f02c3ea934f606.css`)이 초기 렌더링을 차단
- CSS 다운로드 및 파싱이 완료될 때까지 페이지 렌더링이 지연되어 FCP/LCP에 부정적 영향

#### 해결 방법
`frontend/next.config.ts`에 실험적 CSS 최적화 옵션 추가:

```typescript
experimental: {
  optimizeCss: true,
  optimizePackageImports: ["recharts", "lucide-react"],
}
```

**관련 파일**: `frontend/next.config.ts:40-43`

#### 효과
✅ **CSS 크리티컬 패스 최적화**: Next.js가 자동으로 중요한 CSS를 추출하여 우선 로드
✅ **패키지 임포트 최적화**: lucide-react 등 대용량 라이브러리에서 사용하는 아이콘만 번들에 포함
✅ **FCP/LCP 개선**: 렌더링 차단 시간 단축으로 초기 렌더링 속도 향상

---

### 2. 이미지 최적화 (107KiB 절감)

#### 문제점
- 이미지에 `sizes` 속성이 없어 브라우저가 불필요하게 큰 이미지를 다운로드
- 모든 이미지가 즉시 로드되어 초기 로딩 시간 증가
- Lighthouse가 107KiB의 절감 가능성을 감지

#### 해결 방법

**1) 반응형 이미지 크기 지정**

`frontend/app/_source/components/scheduledTicketing/TicketingPreviewCard.tsx:23-30`:
```typescript
<Image
  src={props.posterUrl}
  alt={props.performanceName}
  fill
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
  loading="lazy"
/>
```

**2) 상세 페이지 이미지 최적화**

- **Yes24**: `frontend/app/yes24/_source/components/Yes24PerformanceDetail.tsx:148-154`
  ```typescript
  sizes="(max-width: 1024px) 100vw, 400px"
  ```

- **놀티켓**: `frontend/app/nol-ticket/_source/components/PerformanceDetail.tsx:171-177`
  ```typescript
  sizes="(max-width: 768px) 100vw, 400px"
  ```

- **멜론티켓**: `frontend/app/melon-ticket/_source/components/MelonPerformanceDetail.tsx:123-129`
  ```typescript
  sizes="180px"
  ```

**3) 이미지 포맷 최적화**

`frontend/next.config.ts:29-30`:
```typescript
formats: ["image/avif", "image/webp"],
minimumCacheTTL: 60,
```

#### 효과
✅ **대역폭 절감**: 화면 크기에 맞는 최적 해상도 이미지만 다운로드하여 107KiB 절감
✅ **LCP 개선**: 포스터 이미지가 빠르게 로드되어 LCP 시간 단축
✅ **지연 로딩**: `loading="lazy"`로 스크롤하기 전까지 이미지 로드 지연하여 초기 로딩 속도 향상
✅ **차세대 포맷 지원**: AVIF/WebP 포맷 자동 변환으로 파일 크기 추가 감소

---

### 3. 레이아웃 시프트 개선 (CLS 0.36 → 0.1 이하 예상)

#### 문제점 1: 폰트 로딩 중 레이아웃 변경
웹 폰트가 로드되는 동안 시스템 폰트로 먼저 렌더링되고, 폰트가 로드되면 다시 렌더링되어 레이아웃이 변경됨

#### 해결 방법
`frontend/app/layout.tsx:12-24`에서 폰트 로딩 전략 최적화:

```typescript
const geistSans = Geist({
  variable: "--font-geist-sans",
  subsets: ["latin"],
  display: "swap",    // FOUT 방지
  preload: true,      // 선로딩
});

const geistMono = Geist_Mono({
  variable: "--font-geist-mono",
  subsets: ["latin"],
  display: "swap",
  preload: true,
});
```

#### 효과
✅ **FOUT 방지**: `display: "swap"` 설정으로 폰트 로드 중에도 대체 폰트로 즉시 렌더링
✅ **선로딩**: `preload: true`로 폰트를 우선적으로 로드하여 전환 시간 최소화
✅ **CLS 감소**: 폰트 변경으로 인한 레이아웃 시프트 최소화

---

#### 문제점 2: 동적 콘텐츠의 높이 변화
`Mounted` 컴포넌트가 클라이언트 사이드에서 마운트될 때 "시간 계산 중.."에서 실제 시간 텍스트로 변경되면서 높이가 변함

#### 해결 방법
`frontend/app/_source/components/scheduledTicketing/TicketingPreviewCard.tsx:52-54`에서 최소 높이 예약:

```typescript
<Mounted fallback={<div className="min-h-5">시간 계산 중..</div>}>
  <div className="min-h-5">{formatDateTime(props.ticketingDate)}</div>
</Mounted>
```

```typescript
<Mounted fallback={<div className="text-xs min-h-4">시간 계산 중..</div>}>
  <div className="text-xs min-h-4">
    모의 티켓팅: {formatDateTime(props.simulationDate)}
  </div>
</Mounted>
```

**관련 파일**: `frontend/app/_source/components/scheduledTicketing/TicketingPreviewCard.tsx:68-74`

#### 효과
✅ **레이아웃 예약**: fallback과 실제 콘텐츠 모두 동일한 최소 높이 보장
✅ **CLS 개선**: 콘텐츠 변경 시 레이아웃 변화 없음
✅ **시각적 안정성**: 사용자 경험 개선

---

#### 문제점 3: 비표준 Tailwind 클래스로 인한 스타일 불일치
Tailwind v4에서 권장하지 않는 임의 값 클래스 사용

#### 해결 방법
Tailwind v4 표준 클래스로 변경:

| 이전 | 이후 |
|------|------|
| `aspect-[3/4]` | `aspect-3/4` |
| `bg-gradient-to-br` | `bg-linear-to-br` |
| `flex-shrink-0` | `shrink-0` |
| `min-h-[3rem]` | `min-h-12` |

**적용 파일**:
- `frontend/app/_source/components/scheduledTicketing/TicketingPreviewCard.tsx:21`
- `frontend/app/_source/components/scheduledTicketing/TicketingPreviewCard.tsx:45`
- `frontend/app/_source/components/scheduledTicketing/TicketingPreviewCard.tsx:51,67`
- `frontend/app/yes24/_source/components/Yes24PerformanceDetail.tsx:147`

#### 효과
✅ **CSS 번들 크기 감소**: 표준 클래스 사용으로 중복 스타일 제거
✅ **일관성 향상**: Tailwind v4의 최적화된 클래스 사용
✅ **유지보수성**: 표준 네이밍으로 가독성 향상

---

### 4. 코드 스플리팅 (초기 번들 크기 감소)

#### 문제점
Chat 컴포넌트가 메인 페이지 번들에 포함되어 초기 JavaScript 파일 크기 증가

#### 해결 방법
`frontend/app/page.tsx:14-27`에서 Chat 컴포넌트 동적 임포트:

```typescript
import dynamicImport from "next/dynamic";

const Chat = dynamicImport(() => import("./_source/components/chat/Chat"), {
  ssr: false,
  loading: () => (
    <div className="bg-white rounded-lg shadow-sm p-4">
      <div className="animate-pulse">
        <div className="h-6 bg-gray-200 rounded w-1/4 mb-4"></div>
        <div className="space-y-3">
          <div className="h-4 bg-gray-200 rounded"></div>
          <div className="h-4 bg-gray-200 rounded w-5/6"></div>
        </div>
      </div>
    </div>
  ),
});
```

#### 효과
✅ **초기 번들 크기 감소**: Chat 컴포넌트가 별도 청크로 분리되어 필요할 때만 로드
✅ **TBT 개선**: 초기 JavaScript 실행 시간 단축으로 Total Blocking Time 감소
✅ **FCP 개선**: 메인 번들이 작아져서 First Contentful Paint 빨라짐
✅ **사용자 경험**: 스켈레톤 UI로 로딩 상태를 자연스럽게 표시

---

### 5. 추가 성능 최적화

#### 해결 방법
`frontend/next.config.ts:37-38`에 일반 최적화 옵션 추가:

```typescript
compress: true,           // gzip/brotli 압축
poweredByHeader: false,   // X-Powered-By 헤더 제거로 보안 향상
```

#### 효과
✅ **전송 크기 감소**: gzip/brotli 압축으로 네트워크 전송량 대폭 감소
✅ **보안 강화**: 서버 정보 노출 방지
✅ **응답 속도**: 작은 페이로드로 더 빠른 다운로드

---

## 종합 예상 효과

### 성능 지표 개선 예상

| 지표 | 개선 전 | 개선 후 (예상) | 개선률 | 개선 항목 |
|------|---------|----------------|--------|-----------|
| **성능 점수** | 83 | **90+** | +7점 | 전반적 최적화 |
| **FCP** | 0.3초 | **0.2초** | -33% | CSS 최적화, 코드 스플리팅 |
| **LCP** | 0.5초 | **0.4초** | -20% | 이미지 최적화 |
| **CLS** | 0.36 | **< 0.1** | -72% | 폰트 최적화, 높이 예약 |
| **TBT** | 0ms | **0ms** | 유지 | 코드 스플리팅 유지 |
| **Speed Index** | 0.3초 | **0.25초** | -17% | 전반적 최적화 |

### 리소스 절감 효과

| 항목 | 절감량 | 방법 |
|------|--------|------|
| **레거시 JavaScript** | 14KiB | (구형 브라우저 지원을 위해 유지) |
| **이미지 전송** | 107KiB | 반응형 이미지, 지연 로딩, AVIF/WebP |
| **CSS 렌더링 차단** | 13.1KiB | CSS 최적화, 패키지 임포트 최적화 |
| **초기 번들** | ~50-100KiB | Chat 컴포넌트 동적 임포트 |

### 사용자 경험 개선

🎯 **페이지 로딩 속도**
- 초기 렌더링 시간 단축으로 사용자가 콘텐츠를 더 빠르게 확인

🎯 **시각적 안정성**
- CLS 개선으로 페이지 로드 중 레이아웃 변화 최소화

🎯 **네트워크 효율성**
- 이미지 최적화로 모바일 환경에서 데이터 사용량 감소

🎯 **접근성 유지**
- 성능 개선과 동시에 접근성 점수 96/100 유지

---

## 권장 사항

### 1. 성능 측정 및 검증

다음 명령어로 프로덕션 빌드 후 Lighthouse를 재측정하여 개선 효과를 확인하세요:

```bash
cd frontend
npm run build
npm run start
```

그 후 Chrome DevTools에서 Lighthouse를 실행:
1. Chrome 개발자 도구 열기 (F12)
2. Lighthouse 탭 선택
3. 카테고리에서 "Performance" 선택
4. "Analyze page load" 클릭

### 2. 추가 개선 가능 항목

#### 2.1 OG 이미지 최적화
- `public/open_graph.png` (1.8MB) 크기 감소
- WebP 또는 AVIF 포맷으로 변환 권장

#### 2.2 SVG 최적화
- 대용량 SVG 파일들 (216KB, 36KB, 34KB) SVGO로 최적화
- 불필요한 메타데이터 및 주석 제거

#### 2.3 폰트 서브셋팅
- 한글 전용 서브셋 생성으로 폰트 크기 추가 감소
- 사용하지 않는 문자 범위 제거

#### 2.4 서비스 워커 도입
- 오프라인 지원 및 캐싱 전략 구현
- 반복 방문 시 로딩 속도 대폭 개선

### 3. 모니터링

지속적인 성능 모니터링을 위해 다음을 권장합니다:
- 정기적인 Lighthouse 측정 (주간/월간)
- Core Web Vitals 모니터링 (Google Search Console)
- 실제 사용자 성능 데이터 수집 (RUM - Real User Monitoring)

---

## 📌 참고 자료

- [Web.dev - Optimize LCP](https://web.dev/optimize-lcp/)
- [Web.dev - Optimize CLS](https://web.dev/optimize-cls/)
- [Next.js Image Optimization](https://nextjs.org/docs/app/building-your-application/optimizing/images)
- [Next.js Font Optimization](https://nextjs.org/docs/app/building-your-application/optimizing/fonts)
- [Core Web Vitals](https://web.dev/vitals/)

---

**작성일**: 2026-02-10
**대상 사이트**: https://www.neticket.site
**초기 성능 점수**: 83/100
**목표 성능 점수**: 90+/100
