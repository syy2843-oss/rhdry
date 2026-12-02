# 신예영 개인 포트폴리오

노션 내보내기 ZIP을 기반으로 제작한 독립형 정적 웹사이트입니다.

## GitHub Pages 배포
1. 이 폴더 안의 모든 파일과 폴더를 GitHub 저장소의 최상위(root)에 업로드합니다.
2. 저장소의 Settings → Pages로 이동합니다.
3. Build and deployment에서 Deploy from a branch를 선택합니다.
4. Branch는 main, 폴더는 /(root)를 선택하고 Save를 누릅니다.
5. 배포가 완료되면 표시되는 GitHub Pages 주소로 접속합니다.

## 구성
- `index.html`: 포트폴리오 메인, 검색 및 카테고리 필터
- `projects/`: 각 콘텐츠 상세 페이지
- `content/`: 노션 내보내기 원본 HTML 페이지 24개
- `assets/`: 첨부 이미지(WebP 최적화), CSV 등
- `projects.json`: 카드 목록 데이터
- `style.css`: 반응형 스타일

모든 원본 HTML 페이지를 별도로 보존하고, 내부 페이지 링크 및 로컬 이미지 경로를 사이트 내부 경로로 수정했습니다. 이미지 확대는 갤러리와 원본 콘텐츠 페이지에서 지원합니다.

## 참고
일부 원본 콘텐츠에 포함된 YouTube, Google Apps Script, GitHub 등 외부 링크는 원래 주소를 유지합니다. 해당 외부 서비스는 독립 정적 사이트에 포함되지 않으며, 서비스 상태에 따라 별도로 열립니다.
