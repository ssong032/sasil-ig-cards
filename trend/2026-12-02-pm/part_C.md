# part_C 조사 노트 (2026-12-02 오전 KST, 배치 trend/2026-12-02-pm)

실제 검색 횟수: 구글 뉴스 RSS 검색 6회(전도연, AI 가수 1위, 모레노 각 1~2회), WebSearch 5회, 기사 본문 WebFetch 10회, 위키미디어 공용 API 약 10회(429 여러 번), Openverse 2회.
참고: 구글 뉴스 RSS 링크는 원문으로 바로 열리지 않아(JS 리다이렉트) WebSearch 로 원문 URL 을 찾아 읽음.

## 후보 판단
- c1 전도연 (채택): 서로 다른 언론 3곳 본문(데일리안, 텐아시아, 프레임리스) 일치 + 연합뉴스·MBC·한국경제 등 헤드라인 다수. 동아일보 본문은 인코딩 깨짐으로 헤드라인만 확인.
  - 기사 간 불일치: 고담 어워즈 결과(데일리안·텐아시아·프레임리스는 영화가 각본상·국제장편영화상 수상, 전도연은 주연상 후보였으나 불발; 한 검색 요약은 다르게 표기) 와 발표일(현지 1일 vs 한국 2일) → 카드에 쓰지 않음. 청룡 4관왕 문구도 한 곳뿐이라 '청룡 여우주연상'만 사용.
  - 오스카 후보 발표일(12.15, 1.21)은 한 곳뿐이라 제외.
- c2 AI 가수 1위 (채택, 주의): 중복 점검 결과 trend/2026-12-01-pm 에서 같은 사건('머무르' 11.29 인기가요 1위)을 이미 다룸. 이번 카드는 새로운 전개인 12.01 SBS '인기가요' 제작진 입장 발표를 중심으로 구성. 검수 때 중복 허용 여부 판단 필요하면 이 이슈를 빼도 됨. 점수 수치는 기사마다 달라(4,883 / 4,997) 쓰지 않음. 정체: AI 가수 '머무르', 곡 '꿈꾸던 어른이 되었나요?', 수노(Suno) 사용(스포티비뉴스, 아이뉴스24).
- c3 모레노 (채택): 11.28-am 카드는 계약 만료/전력강화위 보고 시점을 다뤘고, 이번은 12.02 11시 긴급 이사회라는 새 사건. 작성 시각(오전 9시 KST)엔 결과 미발표 → '논의 예정' 시점으로만 서술. 정치·비난 어조 배제, '유력'은 보도라고 명시. 이사회 장소(천안)는 매체별 표기 달라 미기재.

## 출처 URL
c1:
- https://www.dailian.co.kr/news/view/1722201/가능한-사랑-전도연-뉴욕영화비평가협회-2026
- https://www.tenasia.co.kr/article/2026120234694
- https://www.frame-less.co.kr/news/articleView.html?idxno=6323
- https://m.news.nate.com/view/20261202n03929 (동아일보, 인코딩 깨짐), 연합뉴스·MBC·한국경제·머니투데이 헤드라인(구글 뉴스 RSS)
c2:
- https://www.spotvnews.co.kr/news/articleView.html?idxno=1022873
- https://www.inews24.com/view/2032688
- https://imnews.imbc.com/news/2026/society/article/6870097_36918.html (헤드라인), 뉴시스·뉴스1·중앙일보·조선일보 만물상(헤드라인)
c3:
- https://www.news1.kr/sports/soccer/6372306
- https://www.dongbangilbo.co.kr/news/articleView.html?idxno=116286
- 머니투데이(12.01 '오늘(2일) 오전 11시 긴급 이사회'), 연합뉴스TV 단독, 조선일보, JTBC 헤드라인

## 사진 (trend/2026-12-02-pm/src/, 직접 열어 확인)
- c_jeon_press.jpg: Wikimedia Commons "Jeon Do-yeon 2026.jpg", Korea.net(Republic of Korea), CC BY-SA 4.0, 2026.8.25 '가능한 사랑' 제작보고회. 얼굴 크고 선명, 자료사진 표기.
- c_mic1.jpg: Openverse/Flickr "Microphone", Juan_Alvaro, CC BY 2.0 (분위기 자료사진).
- c_wcs1.jpg: Openverse/Flickr "Seoul World Cup Stadium", travel oriented, CC BY-SA 2.0 (자료사진). 모레노 본인 사진은 자유 이용 사진을 못 찾음.
- c_jeon_bfi.jpg 등 쓰지 않은 사진은 삭제.

## 시험 렌더링
임시 디렉터리에서 render_trend.py 로 3개 모두 통과(글자 넘침 없음). 표지 3장 확인. 이 폴더엔 카드 이미지를 남기지 않음. caption 길이 630/606/506자, 해시태그 3개.
