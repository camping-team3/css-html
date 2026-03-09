# AI CSS & HTML Correction Guide (recss.md)

## 1. 핵심 원칙 (Core Principles)
- **`real/` 폴더 절대 보존**: `real/` 폴더에 있는 원본 HTML 파일은 데이터 비교 및 구조 파악용으로만 사용하며, 어떠한 경우에도 수정하거나 삭제하지 않는다.
- **데이터 무결성**: 부트스트랩 스타일로 변환하는 과정에서 원본(`real/`)에 있던 텍스트, 이미지 경로, 데이터 필드, 기능적 요소가 누락되지 않도록 한다.
- **최종 결과물**: 루트 디렉토리의 HTML 파일은 부트스트랩 기반의 클린한 구조를 유지해야 하며, 모든 스타일은 `css/common.css`와 `css/{filename}.css`로 완벽히 분리되어야 한다.

## 2. 작업 프로세스 (Workflow)
1. **비교 분석**: `real/{filename}.html` (원본)과 현재 루트의 `{filename}.html` (작업물)을 대조한다.
2. **누락 복구**: 원본에는 있으나 현재 작업물에서 사라진 텍스트, 태그, ID, 클래스(기능용), 스크립트 등을 식별하여 작업물에 다시 반영한다.
3. **스타일 재정의**: 복구된 요소들에 대해 `html-formatter-guide.md`와 `css-consolidation-guide.md`의 규칙을 적용하여 부트스트랩 클래스를 부여하고 CSS를 추출한다.
4. **검증**: 원본의 모든 데이터가 포함되었는지, 디자인은 부트스트랩 방식으로 유지되는지 최종 확인한다.

## 3. 스타일 가이드 (Style Guide)
- **Framework**: Bootstrap 5 + Custom Semantic Classes (`.fh-`)
- **Primary Color**: #2c5926
- **Border Radius**: 0.75rem
- **File Structure**:
  - HTML (Root)
  - Common CSS (css/common.css)
  - Page CSS (css/{filename}.css)
