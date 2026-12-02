# part_A 조사 노트 (2026-12-02 오전 KST)
- 실제 검색: 구글 뉴스 RSS 4회(노시환 2, 뮌헨 2), WebSearch 4회, 기사 본문 WebFetch 6회, Commons API 약 12회(대부분 429 재시도), Openverse 약 8회, 다운로드 시도 다수(429 반복).
- 중복 확인: trend/*/issues.json 에 노시환·DFB-포칼 없음(11.29 뮌헨은 분데스리가 함부르크전, 다른 경기).
- 채택: (1) 노시환 (2) dfb-포칼. 제외 없음.
- 조사 중 막힌 것: 구글 뉴스 링크 직접 해독은 권한 거부되어 시도하지 않음. 기사 본문은 WebSearch로 찾은 원문 URL을 WebFetch로 확인.

## 1. 노시환 (a1_nohsihwan)
- https://view.asiae.co.kr/article/2026120208454733364 (아시아경제) 마감 2일 07:00, 한화 "남아 2027시즌 준비" 뜻 전달, 지난달 2일부터 30일 협상, 11년 307억, 통산 153홈런, 삼진율 우려
- https://www.newspim.com/news/view/20261202000093 (뉴스핌) 한화 발표 인용, 구단 동의 전제 포스팅 조항, 11년 307억, 재도전 내년 11월 1일 이후, ESPN·MLBTR 분석, 삼진율 4분의 1 초과
- https://www.news1.kr/sports/baseball/6372693 (뉴스1) 30개 구단과 계약 불발, 내년 11월 1일까지 포스팅 자격 없음(본문은 요약만 확인)
- 쓰지 않은 것: 세인트루이스 등 구단 거론, 성적 수치(시즌 표기 불명확), 포스팅 이적료 부담(MLBTR 인용, 단일 출처).
- 사진: 노시환 본인 자유 이용 사진 못 찾음(Commons·Openverse 검색 결과 없음) -> 구장 사진. a_ballpark.jpg: "Daejeon hanwha Life Ballpark 2025.jpg", Seohae1999, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Daejeon_hanwha_Life_Ballpark_2025.jpg (Read로 확인, 관중 얼굴 작게 나옴)

## 2. dfb-포칼 (a2_dfbpokal)
- https://www.newspim.com/news/view/20261202000052 (뉴스핌) 득점 시간, 슈팅 33:12, 김민재 교체명단 미출전, 우르비히 후반 15분 교체, 케인 발목, 키미히 3경기 징계, 3경기 2무1패
- https://isplus.com/article/view/isp202612020010 (일간스포츠) 동일 득점 흐름, 김민재 미출전, 노이어·케인 이탈
- https://news.sbs.co.kr/news/endPage.do?news_id=N1008873228 (SBS) 지난 대회 우승팀, 직전 경기 결과, 코조에보라 힐킥 도움 등
- 쓰지 않은 것: 8강 상대·일정(기사에 없음), 12분 골 득점자(미기재), 경기 장소(미확인), 스포츠조선의 김민재 풀백 전향·부상 기사(별개, 확인 못 함).
- 사진(자료사진, 선수 사진 없음): a_allianz.jpg "Allianz arena daylight Richard Bartz.jpg" CC BY-SA 2.5 (Richard Bartz); a_olympia.jpg "Berlin, Olympiastadion -- 2019 -- 6340.jpg" CC BY-SA 4.0 (Dietmar Rabich). 둘 다 Read로 확인.
- 시험 렌더링: /tmp/claude-0/rr 에서 성공(글자 넘침 없음), 프로젝트 폴더에 카드 이미지 없음. src 에 a_ 파일 3개만 남김.
