# 대나무 판매 랜딩페이지 (무빌드 버전)
이 폴더 그대로 **Vercel**에 올리면 곧바로 동작합니다. 빌드 도구(React/Vite 설치) 없이, CDN으로 React/Tailwind를 불러옵니다.

## 빠른 사용법
1) `index.html` 상단의 `CONFIG` 값을 **브랜드/전화/카카오 채널**로 바꾸세요.
2) 이 폴더를 GitHub 저장소에 업로드합니다.
3) Vercel에서 `New Project` → 해당 저장소 선택 → `Deploy` 클릭.
4) 배포 완료 후 제공되는 주소로 접속. 도메인은 Vercel에서 연결해 주세요.

## 파일 설명
- `index.html` : 페이지 전부가 들어있는 단일 파일. (React 18 + Tailwind CDN + Babel)
- 빌드/패키지 관리가 필요 없어서 운영이 쉽습니다.

## 도메인 연결(요약)
- 도메인 구매처(가비아/후이즈 등)에서 **네임서버**를 Vercel 안내값으로 바꾸면 됩니다.
- Vercel 대시보드 → 프로젝트 → Settings → Domains 탭 참고.

## 수정 팁
- 사진은 Unsplash/Picsum 샘플입니다. 시공 사진으로 교체하세요.
- 카카오 상담 버튼: `https://pf.kakao.com/채널ID/chat` 형식입니다.
- 전화 버튼: 휴대폰에서 터치 시 바로 **전화 앱**이 열립니다.
