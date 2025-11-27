# Data Scientist Portfolio (blank_yn)

이 리포지토리는 데이터 사이언티스트 포트폴리오의 정적 웹사이트 예제입니다.

구조
- site/: 최종 정적 사이트 파일
	- index.html — 랜딩 페이지
	- styles/ — CSS
	- assets/ — 아이콘, 이미지
	- projects/ — 프로젝트별 상세 페이지

로컬 미리보기
간단한 HTTP 서버(예: python)를 사용해 확인할 수 있습니다. 프로젝트 루트에서 아래를 실행하면 브라우저에서 site/ 폴더를 확인할 수 있습니다.

```bash
cd site
python3 -m http.server 8000
# 브라우저에서 열기: http://localhost:8000
```

배포 (GitHub Pages)
1. GitHub 레포 설정에서 Pages 소스(branch/폴더)를 `main` 브랜치의 `/site` 폴더로 지정하거나
2. `gh-pages` 브랜치를 사용해 사이트 파일을 루트로 배포

커스터마이징
- `site/index.html`과 `site/styles/styles.css`를 편집해 제목, 소개, 프로젝트 및 디자인을 변경하세요.
- 프로젝트 상세 페이지는 `site/projects/*.html`에 있습니다.

개발 힌트
- 더 동적인 사이트를 원하면 Vite/React 또는 Next.js로 마이그레이션하고, CI/CD를 이용해 자동 배포하세요.
