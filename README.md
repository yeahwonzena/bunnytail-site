# bunnytail.kr 공식 사이트

정적 사이트(빌드 없음). index.html(소개, 앱, 문의 한 페이지), privacy.html, 404.html, style.css, assets/app-icon.png, CNAME

## 앱 아이콘
assets/app-icon.png 는 임시 그림. 실제 뭐였더라 아이콘(1024x1024 PNG)으로 같은 이름으로 바꾸면 됨.

## 개발자 콘솔에 넣을 주소
- App Store Connect 지원 URL(필수, 연락처 필요): https://bunnytail.kr/#support
- App Store Connect 개인정보 처리방침 URL(필수): https://bunnytail.kr/privacy.html
- App Store Connect 마케팅 URL(선택): https://bunnytail.kr
- Google Play 개발자 웹사이트: https://bunnytail.kr (조직 계정이면 Search Console 인증 필요)

## 배포 전 확인
- [x] 문의 메일: yeahwonzena@gmail.com
- [x] 운영자 이름 비공개 (개인정보 보호책임자는 "bunnytail 운영자"로 표기)
- [ ] privacy.html 노란 표시(서버 호스팅 업체), 위치정보 처리 방식, 탈퇴 메뉴 위치

## 배포: 개인 GitHub + GitHub Pages
1. 개인 계정으로 github.com 로그인 > New repository > 이름 bunnytail-site, Public > Create
2. 저장소 첫 화면의 "uploading an existing file" > bunnytail-site.zip 을 푼 폴더 안의 파일과 assets 폴더를 끌어다 놓기 > Commit changes
3. Settings > Pages > Build and deployment: Deploy from a branch, main, / (root) > Save
4. 같은 화면 Custom domain 에 bunnytail.kr 입력 > Save
5. 도메인 등록업체 DNS 관리:
   | 타입 | 호스트 | 값 |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | yeahwonzena.github.io |
   기존 A, CNAME(파킹 페이지), AAAA 레코드는 삭제
6. DNS 반영 후 Pages 화면에서 DNS check 통과 > Enforce HTTPS 켜기
