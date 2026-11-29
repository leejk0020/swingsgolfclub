# 스윙스 골프클럽 2027 통합 스마트 플랫폼 (SWINGS 2027)

회원용 **통합정보시스템**과 운영진용 **관리자 콘솔**을 하나의 모바일 퍼스트 PWA로 통합한 2027년 신규 회기 시스템입니다.

## 포함된 파일
- `index.html`: 회원 모드 + 관리자 콘솔 통합 단일 웹앱 (구글 스프레드시트 & Apps Script 실시간 연동)
- `manifest.json`: 스마트폰 홈 화면 추가(PWA 앱 설치) 설정
- `sw.js`: 최신 버전 자동 업데이트 Service Worker
- `netlify.toml`: Netlify 자동 배포 및 캐시 제어 설정

## GitHub + Netlify 자동 배포 설정 (5분 완성)
1. **GitHub 새 저장소 생성**: GitHub에서 `swings-golf-2027` 이름으로 새 저장소(Repository)를 만듭니다.
2. **파일 업로드**: 압축 해제한 5개 파일(`index.html`, `manifest.json`, `sw.js`, `netlify.toml`, `README.md`)을 저장소 최상단에 업로드하고 Commit합니다.
3. **Netlify 연동**:
   - Netlify 로그인 → **Add new site** → **Import an existing project** → **GitHub** 선택
   - `swings-golf-2027` 저장소 선택
   - Build command는 비워두고, Publish directory는 `.` (기본값)으로 둔 뒤 **Deploy site** 클릭!
4. **외부에서 PC 없이 수정 & 자동 배포**:
   - 스마트폰 브라우저(또는 GitHub 모바일 앱)에서 GitHub 저장소의 `index.html` 열기 → 연필 아이콘(Edit) → 수정 후 **Commit changes** 클릭
   - 10~20초 내에 Netlify가 자동으로 새 버전을 배포하며, 회원 스마트폰 앱도 자동으로 최신 버전을 불러옵니다.

## 연동된 구글 스프레드시트 DB
- Spreadsheet ID: `1NxqmwBFyQg32dObLvpqPb6j-3hLO8kx5Q1x1dWzSdmA`
- 관리자 콘솔 로그인: 기존 Apps Script `verifyLogin` 비밀번호 그대로 사용 (테스트/오프라인 PIN: `3659`)
