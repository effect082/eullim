# 더 어울림복지사 홈페이지

첨부된 레퍼런스(그라디언트 기반 SaaS 랜딩 디자인)를 바탕으로 제작한 정적 홍보 홈페이지입니다.

## 파일 구성
- `index.html`: 메인 랜딩 페이지
- `styles.css`: 반응형 스타일시트

## 로컬에서 확인
정적 파일이라 브라우저에서 `index.html`을 바로 열어 확인할 수 있습니다.

## GitHub Pages 배포
1. 이 저장소를 GitHub에 푸시합니다.
2. GitHub 저장소에서 `Settings` > `Pages`로 이동합니다.
3. `Build and deployment`에서 `Source`를 `Deploy from a branch`로 선택합니다.
4. Branch를 `main`(또는 사용 브랜치), 폴더를 `/ (root)`로 선택 후 저장합니다.
5. 잠시 후 배포 URL이 생성됩니다.

## 커스터마이징 포인트
- 연락처/주소: `index.html` 하단 `contact`, `footer` 영역
- 색상/톤: `styles.css`의 `:root` 변수
- 섹션 순서 및 문구: `index.html` 각 section 블록
