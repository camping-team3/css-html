# CSS Consolidation & Optimization Guide

## 1. 작업 개요 (Objective)

- 여러 개의 개별 CSS 파일에서 공통적으로 발견되는 디자인 패턴을 추출하여 `common.css`로 통합한다.
- 각 페이지별 CSS 파일은 중복을 제거하고, 해당 페이지에만 고유한 스타일만 남겨 최적화한다.
- 하드코딩된 수치들을 CSS 변수화하여 디자인 일관성과 유지보수성을 높인다.

---

## 2. 분석 및 추출 단계 (Analysis Process)

1. **패턴 매칭**: 제공된 모든 CSS 소스를 비교하여 3회 이상 중복되는 속성 그룹(예: Flexbox 중앙 정렬, 카드 그림자, 버튼 기본형 등)을 식별한다.
2. **디자인 토큰화**: 공통적으로 사용되는 다음 값들을 `:root` 변수로 정의한다.
   - **Colors**: 브랜드 메인 컬러, 배경색, 텍스트 색상, 경계선 색상.
   - **Spacing**: 공통 여백(Padding, Margin) 단위.
   - **Typography**: 기본 폰트 패밀리, 타이틀 및 본문 크기 단계.
3. **클래스명 표준화**: 서로 다른 파일에서 같은 역할을 수행하는 클래스명이 있을 경우, 가장 명확한 이름으로 통일한다. (예: `.btn-submit`와 `.submit-button` → `.btn-primary`로 통합)

---

## 3. CSS 구조 설계 (Architecture)

결과물은 다음과 같은 계층 구조를 가져야 한다.

### A. common.css (공통 스타일)

- **Reset/Base**: 브라우저 기본 스타일 초기화 및 기본 태그(`body`, `a`, `ul` 등) 스타일.
- **Variables**: `:root`에 선언된 디자인 변수들.
- **Layout Utilities**: `.flex-center`, `.container`, `.grid-2-col` 등 범용 레이아웃 클래스.
- **Shared Components**: 버튼, 모달, 입력창, 네비게이션 바 등 공통 UI 컴포넌트.

### B. [filename].css (페이지별 전용 스타일)

- `common.css`에서 제공하지 않는 해당 페이지 특유의 레이아웃이나 특수 효과만 포함한다.
- 가능한 한 `common.css`의 변수를 참조하여 작성한다.

---

## 4. 출력 결과물 형식 (Output Format)

AI는 작업을 마친 후 반드시 다음 순서로 코드를 출력해야 한다.

1. **[Summary Report]**:
   - 어떤 항목들이 공통화되었는지 리스트업.
   - 새롭게 정의된 주요 CSS 변수 목록.
2. **[CSS Variables & common.css]**:
   - `:root` 변수를 포함한 전체 공통 CSS 코드.
3. **[Optimized Individual CSS Files]**:
   - 파일별로 구분하여 중복이 제거된 순수 고유 스타일 코드.
4. **[HTML Update Guide]**:
   - HTML 파일에서 CSS를 호출할 때 `<link>` 태그의 우선순위(common 먼저, 개별 CSS 나중) 안내.

---

## 5. 금지 및 주의 사항 (Constraints)

- **!important 지양**: 명시도 문제를 해결하기 위해 `!important`를 남용하지 않는다.
- **의미 중심 명명**: `.blue-box`와 같은 색상 기반 이름 대신 `.info-container`와 같은 역할 기반 이름을 사용한다.
- **중복 최소화**: 동일한 스타일이 두 번 작성되지 않도록 최대한 `common.css`로 밀어넣는다.
