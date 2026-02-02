## **개요**

이 렌더링 프로세스는 주로

StageMap.tsx 컴포넌트(

**frontend/app/reservations/_source/components/stage/StageMap.tsx**

)에서 이루어집니다. 주요 단계는 다음과 같습니다:

1. URL에서 원시 SVG 문자열을 가져옵니다(Fetch).
2. 좌석 등급에 따라 특정 블록의 색상을 입히기 위해 CSS를 동적으로 생성합니다.
3. CSS와 SVG를 모두 DOM에 주입합니다.
4. 이벤트 위임(Event Delegation)을 사용하여 블록 선택 클릭 이벤트를 처리합니다.

## **구현 상세 (Implementation Details)**

### **1. SVG 가져오기 (Fetching the SVG)**

컴포넌트는 공연장 데이터로부터 `blockMapUrl`을 받습니다. 이 URL을 통해 원시 SVG 마크업을 문자열 형태로 가져옵니다.

```tsx
// StageMap.tsx
useEffect(()=> {
if (!blockMapUrl)return;
constfetchSvg=async ()=> {
try {
// public URL에서 SVG 파일을 fetch
constresponse=awaitfetch(blockMapUrl);
consttext=awaitresponse.text();
// 원시 SVG 문자열을 상태(state)에 저장
setSvgContent(text);
    }catch (err) {
console.error("svg 로딩 에러",err);
    }
  };
fetchSvg();
}, [blockMapUrl]);

```

### **2. 등급과 색상 매핑 (Mapping Grades to Colors)**

시스템은 `venue.blocks` (논리적 블록과 SVG 요소를 `blockDataName`으로 연결)와 `blockGrades` (블록에 등급 부여)를 사용하여 각 블록의 채우기(fill) 색상을 결정합니다.

```tsx
// StageMap.tsx
constblockColorMap = (()=> {
if (!venue?.blocks||!blockGrades)return {};

constmap:Record<string,string>= {};

venue.blocks.forEach((block)=> {
constgrade=blockGrades.find((bg)=>bg.blockId===block.id);
if (grade) {
// 등급 ID를 미리 정의된 색상 객체와 매핑
constgradeKey=String(grade.gradeId)askeyoftypeofgradeInfoColor;
constcolor=gradeInfoColor[gradeKey]?.fillColor;
if (color) {
map[block.blockDataName]=color;
      }
    }
  });

returnmap;
})();

```

### **3. 동적 CSS 주입 (Dynamic CSS Injection)**

SVG DOM을 직접 수정하는 것(속도가 느리거나 복잡할 수 있음) 대신, 컴포넌트는 `data-block-name` 속성을 가진 SVG 요소를 타겟팅하는 CSS 문자열을 생성합니다.

```tsx
// StageMap.tsx
constdynamicStyles=Object.entries(blockColorMap)
  .map(
    ([name,color])=>`
      /* 일치하는 data-block-name을 가진 SVG 요소를 타겟팅 */
      [data-block-name="${name}"] {
        fill:${color} !important;
        transition: opacity 0.2s;
      }
      [data-block-name="${name}"]:hover {
        cursor: pointer;
      }
    `,
  )
  .join("\n");

```

### **4. `innerHTML`을 사용한 렌더링**

컴포넌트는 생성된 CSS를 `<style>` 태그 안에, SVG 콘텐츠는 `dangerouslySetInnerHTML`을 사용하여 렌더링합니다. 이를 통해 CSS 스타일이 주입된 SVG 요소에 즉시 적용될 수 있습니다.

또한 svg는 서버에서 직접 가져오는 것이기에 XSS같은 공격 경로는 불가능하다 생각하여 안전상 문제도 없다 판단했습니다.

```tsx
// StageMap.tsx
<>
{/* 생성된 CSS 주입 */}
<style>{dynamicStyles}</style>

{/* SVG 콘텐츠 주입 */}
<div
className="..."
dangerouslySetInnerHTML={{
__html:svgContent ?svgContent :"",
    }}
onClick={handleStageClick}
/>
</>

```

### **5. 상호작용 처리 (이벤트 위임)**

모든 SVG 경로(path)에 클릭 리스너를 붙이는 대신, 컨테이너에 하나의 클릭 리스너를 부착합니다. `closest` 메서드를 사용하여 클릭된 요소가 관련 블록(`data-block-name`을 가짐)인지 확인합니다.

```tsx
// StageMap.tsx
consthandleStageClick= (e:React.MouseEvent<HTMLDivElement>)=> {
consttarget=e.targetasHTMLElement;
// data-block-name을 가진 가장 가까운 상위 요소를 탐색
constblockElement=target.closest("[data-block-name]");
constblockName=blockElement?.getAttribute("data-block-name");

if (blockName) {
// 해당하는 논리적 블록을 찾아 선택 처리
constblock=venue?.blocks.find((b)=>b.blockDataName===blockName);
if (block) {
handleSelectArea(String(block.id));
    }
  }
};

```

## **요약**

이 접근 방식은 시각적 표현(SVG)과 로직(React 상태)을 분리합니다. SVG는 유효한 `data-block-name` 속성만 가지고 있으면 됩니다. React 컴포넌트는 모든 데이터 바인딩과 스타일링을 CSS를 통해 외부에서 처리하므로, 업데이트가 효율적이며 SVG 마크업을 깨끗하게 유지할 수 있습니다.