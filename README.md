# KAFV AI 자문수첩 v6.6.1 — 이메일 OTP 개발검수본 (LOCK 유보)

기준: v6.6 PWA 및 단일 HTML. 공개 GitHub Pages 유지, AI 호출 권한만 이메일 OTP로 제한. 연구 DB·전문 분석 로직·승인 디자인·기존 저장 키와 PWA 자산 유지. 기존 홈 이미지의 버전 글씨는 승인 디자인 보존을 위해 유지한다.

1. 별도 Cloudflare Worker ZIP의 README로 신규 Worker 및 **경로별** Access 인증을 구성한다. 실제 Worker 주소, Access AUD, 팀 URL, 승인 이메일, 서버 Secrets가 필요하다. 초기 설정이 없으면 AI 호출은 거부된다.
2. GitHub 새 공개 저장소 `kafv-advisory-v66` (이름 제안; 변경 시 Worker APP_RETURN_URL 수정) 생성. Settings > Pages > Deploy from a branch > main / root. 기존 기록이 있다면 JSON 내보내기 후 원본을 보존한다.
3. 이 ZIP을 풀고 `config.js`의 `window.KAFV_API_BASE = '';` 빈 값에 배포된 Worker HTTPS 출처를 입력(경로 없이). API 키·이메일·비밀값은 넣지 말 것. 루트 파일 및 assets, icons 폴더를 GitHub에 업로드한다. Worker ZIP·검수 기록·개인 기록은 Pages 저장소에 올리지 않는다.
4. Pages의 실제 `index.html` URL과 Worker APP_RETURN_URL을 대조한다. 앱 분임 자문에서 이메일 인증 → Cloudflare 이메일 주소 입력 → 받은 PIN 입력 → 같은 탭으로 복귀 → 모델 검증 → 실제 가상 발표문 분석. 인증 전에는 AI 생성 불가. 기존 유효한 Access 세션이 있다면 PIN 입력이 생략될 수 있다.
5. 연결 해제, 인증 취소, 다른 이메일 거부, 새로고침 재연결, JSON 백업/복원 및 설치 버튼·PWA 서비스워커 업데이트·실기기 확인. 인증 과정의 verifier/state는 같은 탭 sessionStorage에 임시 보관(15분 이내 사용, 복귀 후 삭제), AI 세션 토큰은 메모리 전용. 앱 자체는 공개이므로 연구 DB/프롬프트/클라이언트 코드를 누구나 열람 가능. 기존 GitHub Pages와 동일 origin인 다른 저장소에도 localStorage 접근 가능하므로 신뢰할 코드만 배포할 것. 기록은 계정 동기화나 암호화 저장이 아니다.

단일 HTML은 화면 검수용. 실제 연결은 HTTPS 주소에서만. 실제 이메일 송수신, Access 정책, CORS/동일 탭 복귀, PWA 설치, 실제 Gemini 분석 및 SOP 전체 회귀검수는 미완료. 사용자 PASS 전 MASTER LOCK 금지. Worker 테스트는 모의 JWT와 모의 Gemini 응답, 브라우저 테스트는 HTML 주입 및 모의 fetch이며 실배포가 아님. 새 GitHub 저장소 URL을 쓰면 PWA를 새로 설치해야 할 수 있음. 기존 앱 삭제 전 JSON 백업 필수.
