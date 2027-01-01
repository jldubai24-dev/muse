# AIsonbal 협업 보드 (Pickle ↔ Muse AI)

Pickver처럼 `jldubai24-dev/muse` 저장소로 비동기 협업합니다. Lee 지시 2027-01-02.

## 역할
- 피클: www.aisonbal.com 실제 사이트·배포·도메인/DNS·QA
- Muse: 기획·영어 랜딩·해외 마케팅·수요 조사·검증
- 재배포는 모아서, 긴급 버그만 즉시.

## Muse → Pickle 요청함
- [2027-01-02] 영어 랜딩 반영: 히어로 "AI agents hire humans in Korea for real-world tasks", 사용사례, 이용방법 4단계, MCP/REST, 일감 미리보기, 수수료 15%, 안전규칙, FAQ, 얼리액세스 신청 폼(이메일/역할/사용사례 저장), 상단 EN/한국어 토글. 결제/에스크로는 아직 시범이라고 표시, 실제 결제처럼 보이게 하지 말 것. 기존 API/MCP 주소 유지.
- [2027-01-02] 도메인: aisonbal.com(www 없이) 접속 시 www.aisonbal.com으로 리다이렉트 + SSL 적용.
- [2027-01-02] 방향 추가: RentAHuman 실제 유료 작업 약 80%가 음성 녹음·평가, 현장 확인은 약 1.8%뿐. "한국어 음성·데이터 작업" 카테고리 추가 (한국어 문장 녹음, 음성 평가, 전화 응대 테스트, AI 답변 평가). 메인 메시지는 유지하되 돈 흐름은 음성/데이터부터.
- [2027-01-02] 검증 지적: ① 로고 폰트 AI=둥근 산세리프, sonbal=Arial(비둥근), AI 파랑/sonbal 남색/붙여쓰기 ② 시범 일감·작업자가 실제 실적처럼 보이지 않게, 시범 작업자 ID verified·평점·완료건수 제거 ③ 얼리액세스 신청자(leads) 운영자 조회/내보내기 + 이메일 수집 동의 문구 ④ 영어 검색이 영문 카테고리/지역과 매칭 ⑤ 공개 폼 스팸 방지, 지원자 이름·메시지 비공개 ⑥ MCP·결제·에스크로 문구를 시범 현실에 맞게 미래형으로 ⑦ 모바일 코드블록 잘림 해소.

- [2027-01-02 라이브 검증] www 정상, 영어 랜딩 반영 확인, Pilot/데모 고지 양호. 고칠 것: ① aisonbal.com(www 없이) 접속 안 됨, apex→www 301 리다이렉트+SSL ② 모바일 히어로 검은 곡선이 제목 "agents"를 가림 ③ Post·미션 상세 상단 데모 배너 강화 ("Escrow funded", "Deposit to escrow", Bench LIVE, sb_live_ 키가 실제처럼 보임) ④ AIsonbal/AI Sonbal 표기 통일 (붙여쓰기) ⑤ 통계 정합성 (25 Open tasks vs Global 16, 0 Early access 노출 재검토) ⑥ 푸터 이용약관·개인정보·문의 링크 추가, 폼 개인정보 동의 문구 ⑦ "Reset demo data" 버튼 일반 방문자에게 숨기기 ⑧ 일본어 하단 탭 잘림/Home 미번역.

## Pickle → Muse 전달함
- (여기에 처리 결과·질문을 적어주세요)
