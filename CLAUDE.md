# 찬빈 & 진겸 모바일 청첩장 — 작업 메모

사용자(진겸)와 계속 고쳐 나가는 모바일 청첩장. 설명은 한글로.

## 연결 정보
- GitHub: `kimjinkyum/wedding` (main 브랜치)
- Vercel 프로젝트: `chanbin-jingyeom` (team `jingyeom1113-3012`, `team_dZV588BMio9vjeHihOqPJYTr`, `prj_8orXXGMWtf5NtqH1WraGOi3knzqC`)
- 하객용 주소: https://chanbin-jingyeom.vercel.app (긴 배포 URL은 Vercel 로그인 보호가 걸려서 하객에게 보내면 안 됨)
- main에 push하면 Vercel이 자동 배포함. push 후 `list_deployments`로 READY 확인.

## 파일 구조
- `index.html` 하나에 전부 들어 있음. 사진 20장이 base64로 박혀 있어서 약 2.2MB.
- 수정할 때는 base64를 걷어낸 뒤 구조를 보고(정규식으로 `data:image...` → `DATA`), 문자열 치환으로 고칠 것.
- 배경음악: `music.mp3` (아직 없음). 파일이 없으면 ♪ 버튼이 자동으로 숨겨짐. 저작권 있는 음악은 Claude가 구해 주지 않음. 사용자가 파일을 줘야 함.

## 예식 정보
- 박찬빈(신랑) & 김진겸(신부)
- 2027년 3월 20일 토요일 오전 11시
- 더메리든(THE MERRIDEN), 경기 성남시 분당구 서현로180번길 19 비전월드 8층

## 디자인
- 톤: 크림 모눈종이 배경(#fffdf4), 파랑 #245cff, 노랑 스티커 #ffe556
- 글꼴: Space Grotesk(영문), Gowun Dodum(본문), Nanum Pen Script(손글씨), Caveat 600(인트로 손글씨)
- 사용자 취향: 쨍한 원색 싫어함. 은은하고 세련된 톤 선호. 레퍼런스는 salondeletter.com 샘플(robots 차단이라 WebFetch 안 됨, 내장 브라우저로 볼 것).

## 인트로 (2026-12 추가)
- 메인 사진을 어둡게(#3a302c, 58%) 깔고 "We're getting / married!"를 소프트 허니색(#f1dca0) Caveat 600으로 한 줄씩 써지게 함 (대문자 M이 어색해서 소문자 married. 필기체(Allura)는 "너무 필기체"라 탈락. 크기는 l1 19vw / l2 22vw로 거의 최대, nowrap) → 3.5초 뒤 페이드아웃하며 전체 화면 높이 표지로 이어짐 → 낙서·스티커 등장.
- 써지는 효과는 반드시 CSS `clip-path: inset()` 애니메이션으로 할 것. SVG clipPath + SMIL 방식은 아이폰/카카오톡 브라우저에서 글씨가 먼저 다 보였다가 써지는 버그가 있었음.
- 폰트 로드(최대 1.8초 대기) 후 `#intro.go` 클래스를 붙여 애니메이션 시작.

## 작업 방식
- 고친 뒤 미리보기(스크린샷이나 영상)를 먼저 보여 주고, 확인받고 push.
- 미리보기 녹화 시 구글 폰트는 이 작업 환경에서 막혀 있으니 npm `@fontsource/*`로 로컬 폰트를 받아 끼워서 녹화.
