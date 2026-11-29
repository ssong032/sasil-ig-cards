# Part A (스포츠) 조사 노트 · 2026-11-29 09:05~09:13 KST

## 실제 검색 횟수
- 구글 뉴스 RSS 검색 4 (2회는 URL 인코딩 오류로 400, 성공 2: "레알 마드리드 알라베스", "신지아 그랑프리")
- 네이버 뉴스 검색 3 (레알 2, 신지아 1)
- WebFetch 1 (구글 뉴스 링크, 본문 못 읽음), WebSearch 0
- 기사 본문 curl 8 (인터풋볼, 일간스포츠 2회, 마이데일리, 엑스포츠뉴스(10월 기사, 감독 확인용), 포포투, 연합뉴스, 뉴시스)
- 위키미디어 API 6 (429 2회), Openverse 3 (429 2회)
- 사진 다운로드 11 (성공 9, 실패 2: 429 1, 400 1)

## 후보 판단
| 후보 | 출처 | 판단 |
|---|---|---|
| real madrid vs deportivo alavés standings | 트렌드 1000+ (관련: klasemen real madrid vs alavés 200+, реал мадрид – алавес 100+, real madrid đấu với alavés 100+) | 채택 (A1). 기존 trend/*/issues.json 에 레알·알라베스·벨링엄·음바페 없음. 오전 이강인 카드(엘체전)와 다른 경기 |
| 피겨 신지아 시니어 그랑프리 첫 금 | 구글 뉴스 주요 뉴스(연합뉴스TV) | 채택 (A2). 중복 없음. **주의: 신지아는 2008년생(기사상 '18세', 세화여고 재학)으로 민법상 미성년자.** 공개 국제대회 성적 보도라 위험은 낮다고 보지만, 가이드의 '미성년자 관련' 제외 규칙에 걸리는지 검수부 판단 필요. 카드에는 나이·학교를 쓰지 않음 |
| 대체 후보 | - | 두 후보 모두 확보돼 따로 만들지 않음. (FC서울, GS칼텍스는 이미 다룸) |

## A1 레알 마드리드 1-2 알라베스 출처
- 인터풋볼 https://www.interfootball.co.kr/news/articleView.html?idxno=699471 (11.29 06:54): 29일 05시 KST, 베르나베우, 14라운드, 1-2, 공식전 10연승 마감, 승점 33 3위, 아틀레티코 단독 2위, 전반 22분 하위선 백패스 실수 후 마르티네스 득점, 후반 16분 페레스, 후반 24분 벨링엄 패스→음바페 득점, 후반 43분 벨링엄 다이빙 반칙 퇴장, 10명, 무리뉴 감독
- 마이데일리 https://www.mydaily.co.kr/page/view/2026112908545124798 (11.29): 1-2, 22분 토니 마르티네스·16분 앙헬 페레스·24분 음바페, 벨링엄 경고 누적 퇴장, 10연승 마감, 3위, 11승3패 승점 33, 아틀레티코 승점 34, 바르셀로나 승점 36 (30일 14라운드 경기 예정). (점유율 74%, 슈팅 24-8 등 통계는 1곳뿐이라 미사용)
- 포포투 https://www.fourfourtwo.co.kr/news/articleView.html?idxno=101479 (11.29 07:25): 리그·UCL 포함 공식전 10연승 중단, 득점 경과, 음바페 골 벨링엄 도움, 벨링엄 경고 누적 퇴장, 3위, 아틀레티코 2위(34), 바르셀로나 36·한 경기 덜 치름
- 일간스포츠 https://isplus.com/article/view/isp202611290013 (11.29 08:45) 제목: "하위선 치명적 백패스 실책→벨링엄 다이빙 경고 누적 퇴장…레알, 알라베스에 1-2 충격패"
- 참고(감독 확인): 엑스포츠뉴스 https://www.xportsnews.com/article/2206753 (10.12) 레알 사령탑 조세 무리뉴. 카드에는 감독 미언급
- VAR 관련 내용은 국내 기사 2곳에서 확인 못 해 쓰지 않음. 퇴장 시각(후반 43분)은 1곳뿐이라 "막판"으로만 씀

## A2 신지아 NHK 트로피 우승 출처
- 연합뉴스 https://www.yna.co.kr/view/AKR20261128049051007 (11.28 19:50 종합): 28일 도쿄 게이오 아레나 도쿄, ISU 그랑프리 6차 NHK 트로피, 프리 145.53(TES 77.55·PCS 67.98), 총점 220.84, 지바 모네 214.57, 6.27점 차, 쇼트 1.81점 열세, 쇼트 75.31, 쇼트·프리·총점 개인 최고, 2022 NHK 김예림 이후 4년 만, 유영 199.99 동메달, 랭킹포인트 20점·6위 구바노바 22점으로 파이널 탈락
- 뉴시스 https://www.newsis.com/view/NISX20261128_0003887264 (11.28 19:41): 위 수치 동일 + 김연아·김예림 이어 한국 선수 3번째 시니어 GP 금, 종전 총점 최고 212.43 → 8.41점 상승, 파이널 2점 차
- 제목 교차 확인: 일간스포츠 "1.81점 열세 뒤집은 '개인 최고 220.84점' 대역전극…NHK 트로피서 생애 첫 시니어 그랑프리 금메달", 이데일리 "1.81점 뒤졌던 신지아, 6.27점 차로 뒤집고 첫 피겨 그랑프리 金", 머니투데이·스타뉴스 "'김연아·김예림 다음은 나'"

## 사진 (모두 자료사진, trend/2026-11-29-pm/src/)
- a_bellingham.jpg (A1 표지): File:Jude Bellingham England v Ghana 23 June 2026-061 (cropped).jpg, Bryan Berlin (Own work), CC BY-SA 4.0, 2026-06-23 월드컵 잉글랜드-가나전 https://commons.wikimedia.org/wiki/File:Jude_Bellingham_England_v_Ghana_23_June_2026-061_(cropped).jpg (잉글랜드 유니폼 엠블럼·나이키 로고가 옷에 작게 보임)
- a_bernabeu.jpg (A1 2·3장 띠): File:Estadio Santiago Bernabeu (53987507417).jpg, Daniel from Glasgow (Flickr), CC BY 2.0, 2024-09-11 https://commons.wikimedia.org/wiki/File:Estadio_Santiago_Bernabeu_(53987507417).jpg (전광판 왕관 그래픽은 band_focus 1.0 으로 거의 잘림, 빈 관중석·잔디)
- a_shinjia.jpg (A2 표지): File:Shin Ji-a at Womens Short Program at 2026 ISU World Figure Skating Championships Prague 05.jpg, Dillon Sachs (Own work), CC BY-SA 4.0, 2026-03-25 https://commons.wikimedia.org/wiki/File:Shin_Ji-a_at_Womens_Short_Program_at_2026_ISU_World_Figure_Skating_Championships_Prague_05.jpg
- a_shinjia2.jpg (A2 띠): 같은 시리즈 01, Dillon Sachs (Own work), CC BY-SA 4.0 https://commons.wikimedia.org/wiki/File:Shin_Ji-a_at_Womens_Short_Program_at_2026_ISU_World_Figure_Skating_Championships_Prague_01.jpg
- 검토 후 미사용: 베르나베우 내부 다른 사진 3장(Real Madrid 로고 전광판이 큼), Zoser 2024 베르나베우 사진(바이에른·레알 엠블럼, 광고판)

## 테스트 렌더
scratchpad/testA 에서 render_trend.py 통과 (글자 넘침 없음). 표지 얼굴 위치·띠 사진 확인 완료.
