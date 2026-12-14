# SSWCK LAB

**Interactive Science & Technology Lab**

과학적 원리와 자연현상을 웹 기반 3D 시뮬레이션 및 인터랙티브 콘텐츠로 구현하고,
수학적·물리적 모델과 한계까지 투명하게 기록하는 개인 디지털 과학 연구실 플랫폼입니다.

## Architecture

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES Modules)
- **3D & Visualization:** Three.js, WebGL, D3.js / Chart.js
- **Documentation:** Markdown (`marked.js` + `DOMPurify` + `KaTeX`)
- **Hosting:** GitHub Pages (Monorepo, 프로젝트별 독립 실행 환경 격리)

## Directory Structure

- `data/projects.json`: 플랫폼 및 프로젝트 메타데이터
- `content/*.md`: 프로젝트별 과학적 배경, 수식 모델, 한계 및 참고 문헌
- `simulations/*`: 프로젝트별 독립 실행 시뮬레이션
- `assets/*`: 플랫폼 공통 스타일, 스크립트, 이미지 리소스

## Local Development

ES Module 및 `fetch()` 동작을 위해 로컬 정적 서버로 실행합니다.

```bash
python -m http.server 8000
```
