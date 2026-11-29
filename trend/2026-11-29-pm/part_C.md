# Part C (사회·경제) 조사 노트, 2026-11-29 오후
- 조사 시각: 2026-11-29 09:05~09:20 KST
- 실제 검색 횟수: 구글 뉴스 RSS 4(첫 4회는 URL 인코딩 오류로 400, 재시도 4회 성공 = 총 8 요청), Bing 뉴스 RSS 9, 네이버 뉴스 검색 페이지 curl 3, WebSearch 2, WebFetch 2(실패: msn 본문 없음, mk 차단), 기사 본문 curl 14(성공 11, 실패: mk 403, 연합뉴스TV 403, 동아 연결 끊김), MSN 콘텐츠 API 1(성공), 위키미디어 API 4(성공 1, 429 3), 위키미디어 원본 다운로드 6(성공 2, 429 4), Openverse 검색 16(성공 11, 429 5), 플리커 사진 다운로드 13(성공 13)
- 트렌드 RSS(src/tr.xml): 순찰 200+, 토익 200+

## 후보 판단
| 후보 | 판단 |
|---|---|
| C1 순찰(200+) / 순찰 중 족구 경찰관 정직 불복 패소 | 채택. 경찰관 실명 없음(기사도 'A 경위'). 법원이 확인한 사실과 판결 이유만 |
| C2 토익(200+) / 부정행위 사후 통보제도 없음 + 29일 시험장 대책 | 채택(조건부). 11-28-am '국가자격시험 전파탐지기'와 달리 '성적 무효가 돼도 제출 기관에 통보 안 됨'과 오늘 토익 시험장 대책이 핵심. **주의: '사후 통보 체계 없음'은 연합뉴스 단독 취재(11.29)이고, 매일경제 '사후 검증 깜깜이' 기사는 본문 열람 실패(403). 카드·캡션에 "연합뉴스 취재에 따르면"으로 주체를 밝힘. 시험장 대책(안경 보안 스티커, 샤프·모자 금지 등)은 지디넷·SBS·연합뉴스 3곳 확인.** 검수에서 2곳 원칙 미충족으로 보면 보류 |
| C3 GS 동해 AI 데이터센터 착공 | 채택(뉴스 출처). 규모·투자 숫자 5곳 교차 확인. 대통령 참석은 사실이지만 정치색 배제 위해 카드에서 뺌 |
| C4 2037년 65세 정년 입법 | 제외. 기사 대부분이 '여당 중재안 vs 노사 반발' 구도로, 정당 주도·노사 공방 없이 중립적으로 쓰기 어려움 |

## 출처 URL
C1 순찰 중 족구 경찰관
- 연합뉴스 11.29: https://www.yna.co.kr/view/AKR20261127159400054 (광주지법 행정1부 기각, 여수경찰서 관내 파출소 A 경위, 지난해 9월 7일, 약 35분, 테이저건·무전기 순찰차 바닥, 운동복, 112 신고, 축소 보고, 원고 주장 '1회 짧은 일탈·치안 공백 없음', 판시 문구)
- KBC광주방송 11.28: https://www.ikbc.co.kr/article/view/kbc202611280022 (오후 2~4시 순찰 명령, 근무 전 지인과 전화로 약속 = '계획된 근무 태만', 112 보고 체계 혼선, '중대한 차질 입증 안 돼도 정직 이상 가능', 성실·복종·품위유지 의무 위반. 이 기사는 '총기'라고 표현)
- 전남일보 11.29: https://www.jnilbo.com/news/articleView.html?idxno=90000087617 (연합뉴스와 같은 사실, 테이저건·무전기, 소송비용 원고 부담)
- 남도일보 11.28: https://www.namdonews.com/news/articleView.html?idxno=930692 (계획된 근무태만, 축소보고, 공원 주변 순찰 명령)
- 광주MBC 11.28: https://kjmbc.co.kr/NewsArticle/1547804 (계획된 근무태만, 35분, 정직 1개월. 단 '지난 9월'로 표기, 다른 매체는 '지난해 9월 7일' → 다수 쪽 채택)
- 참고: 관할 '밖' 공원 여부는 매체마다 달라(연합·전남일보 '관할지 밖', KBC·남도일보 '그 공원 일대 순찰 명령') 카드에서 뺌. '총기' 대신 다수 매체 표현 '테이저건'

C2 토익 사후 통보
- 연합뉴스 11.29: https://www.yna.co.kr/view/AKR20261127158500004 (성적 무효 시 기업·인사처 자동 통보 체계 없음, 주관사는 요청 시만 회신, 텝스 주관사 발언, 인사처 '최근 5년 사후 무효 사례 없음'·'협의 중', 5·7급 영어 대체, 5월 토익 AI 안경 2명 적발). MSN 전재본으로 원문 재확인: https://www.msn.com/ko-kr/news/national/ar-AA2irHGm
- 매일경제 11.29 "AI 안경 쓰고 토익·텝스 만점?…부정행위 사후 검증 '깜깜이'": https://www.mk.co.kr/news/society/12220814 (제목만 확인, 본문 열람 실패)
- 지디넷코리아 11.26: https://zdnet.co.kr/view/?no=20261126193500 (29일 정기시험부터 6가지 대책: 안경 전수검사·보안 씰, 책상 위 연필 2·지우개·신분증·아날로그 시계만, 샤프 금지, 모자 금지, 사후 적발 강화)
- SBS 11.27: https://news.sbs.co.kr/news/endPage.do?news_id=N1008865893 (안경 보안 스티커, AI 기기 적발 시 4년 응시 제한)

C3 GS 동해 AI 데이터센터
- 연합뉴스 11.28: https://www.yna.co.kr/view/AKR20261128029800062 (아시아 최대 규모, 북평제2일반산단, 총 2.4GW·최대 120조원 중 1단계, GW급 첫 착공(강원도 설명), 100MW부터, 2028년부터 순차 완공·2029년 1단계 준공, 해수 냉각 가능성)
- 에너지신문 11.28: https://www.energy-news.co.kr/news/articleView.html?idxno=230162 (8만 평, 700MW+500MW, 2028년 2분기 100MW 첫 센터, 투자비 약 30조·최대 120조, 7만 명·1000명, 허태수 회장 발언)
- 더팩트 11.28: https://news.tf.co.kr/read/economy/2394552.htm (1단계 15조, 30조/120조, 7만/1000명)
- 전기신문 11.28: https://www.electimes.com/news/articleView.html?idxno=375416 (아시아 최대, 2.4GW·120조, 첫 착공, 2029년 가동)
- 소비자가만드는신문 11.28: https://www.consumernews.co.kr/news/articleView.html?idxno=769332 (15조, 8만 평, 2028년 2분기, 30조/120조)
- 참고(목록만): 조선일보 11.28 "해뜨는 '동해'가 AI 거점으로... GS, 아시아 최대 데이터센터 첫 삽"

## 사진 (모두 자료사진, src/)
- c_police3.jpg: "Damyang Police Patrol car", hyolee2, CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=44762707 (C1 표지. 번호판은 focus 0.8로 잘라냄, 경찰 마크는 차량 도색)
- c_jokgu2.jpg: "Playing Jokgu", Ha98574 (Min's), CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=11937715 (C1 띠, 족구 대회 원경, 얼굴 식별 불가, 사건과 무관 명시)
- c_exam2.jpg: "Project 365 #147: 270509 Testing Times Ahead", comedy_nose, Public Domain Mark 1.0, https://www.flickr.com/photos/23408922@N07/3571102858 (C2 표지, 빈 시험장)
- c_exam4.jpg: "exam", kalleboo, CC BY 2.0, https://www.flickr.com/photos/82365211@N00/2214499687 (C2 띠, 성인 응시자 원경, 토익과 무관 명시)
- c_dc1.jpg: "Virginia Tech - data center", cbowns, CC BY-SA 2.0, https://www.flickr.com/photos/15417585@N00/2414578731 (C3 표지, 위쪽에 작은 SGI 로고)
- c_dc3.jpg: "San Antonio data center", Robert Scoble, CC BY 2.0, https://www.flickr.com/photos/35034363287@N01/2340202215 (C3 띠)
- 내려받았다 지운 것: 토익 교재 표지 사진(표지 디자인 저작물), 일본 경찰차(한국 아님), 학생 얼굴이 크게 나온 시험 사진(미성년 가능성), 기타 시험장·서버 사진
- 동해시 풍경 자유 이용 사진은 위키미디어 429로 못 구함

## 테스트 렌더
/tmp/claude-0/-home-user-sasil-ig-cards/94190121-7e34-5a6f-a56d-f8a907fcd059/scratchpad/testC 에서 3개 모두 넘침 없이 렌더, 01~04 확인 완료.
