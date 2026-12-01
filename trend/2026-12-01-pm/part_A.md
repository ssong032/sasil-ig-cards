# Part A (스포츠) 조사 노트 · 2026-12-01 09:05~09:15 KST (시스템 시계 기준)

## 실제 검색 횟수
- 구글 뉴스 RSS 검색 10 (신유빈 / 히샬리송 / 이현중 / 뉴질랜드 인도 크리켓(0건) / 탁구 스웨덴 8-2 / 신유빈 기권 복귀 / 탁구 3연승 / 탁구 스웨덴 / 혼성단체 월드컵 중국전(0건) / 임종훈 신유빈 스웨덴 / 탁구 혼성 월드컵 / ITTF 혼성 팀 월드컵 중 when:1d·2d·7d로 실행, 모두 응답 성공)
- 네이버 뉴스 검색 6 (기사 원문 URL 찾기용: 탁구 3, 이현중 2, 탁구 최신순 1)
- 기사 본문 curl 약 22 (olympics.com 2회 연결 실패, news1 2건 본문 없음, 파이낸스투데이 2건은 2025년 기사로 보여 미사용)
- 위키미디어 API 1회 (검색어 2개: Shin Yu-bin, Lee Hyun-jung basketball, 429 없음), Openverse 5 (table tennis match, table tennis ball paddle(0건), basketball arena three point, ping pong ball, table tennis racket)
- 사진 다운로드 5 (모두 성공), 자르기 1 (a_shin_face.jpg)
- WebSearch/WebFetch 0

## 후보 판단
| 후보 | 판단 |
|---|---|
| A1 "신유빈" (트렌드 200+) 탁구 혼성단체 월드컵 2연승 | **채택**. 기존 trend/*/issues.json 에 신유빈·탁구 없음. 각도: "작년엔 신유빈 부상 공백 속 첫 노메달(4위) → 올해 돌아오자 2연승" + 독특한 게임 합산 방식 |
| A2 "히샬리송" (트렌드 500+) | **제외**. 구글 뉴스 15건 전부 "맨유가 영입 검토/후보 명단" 이적설(인터풋볼·조선·스포츠조선·스타뉴스·MHN 등, 출처는 해외 매체 인용). '토트넘 명단 제외'도 이적설 기사 안의 배경 묘사일 뿐 확인된 새 사건 기사가 없음. 지시대로 이적 루머라 제외 |
| A3 이현중 (뉴스) G리그 4점 → 16점 반등 | **채택**. 11-28-am "남자농구"(이현중이 빠진 카타르전)와 다른 사건. 단 "브로니와 나란히 3점슛 3개"는 스타뉴스만 명시해 카드에서 뺌 |
| A4 "new zealand vs india" (트렌드 200+) 크리켓 2차 테스트 | **제외**. 한국어 구글 뉴스 0건, 한국 관련 각도 없음 |

## A1 신유빈 출처
- MBC 뉴스데스크 https://imnews.imbc.com/replay/2026/nwdesk/article/6869811_37004.html (11.30): 혼성 단체 월드컵 2연승, 영국전 여자 단식 3-0, 합계 8-1, 2년 만의 메달 탈환 도전. (MBC만: 이달 초 국제대회 기권·한 달 만 복귀, 오른팔 테이핑, 첫 게임 1-4에서 연속 8득점 → 카드 미사용)
- 조선일보(OSEN 서정환) https://www.chosun.com/sports/sports_general/2026/11/30/GMYTMMBUGRSGGMJQGRSGKZRQMM/ (11.30): 30일 청두, 애나 허시 3-0(11-6, 11-5, 11-8), 혼합복식 박강현-김나영 3-0, 장우진 2-1, 8-1 승, 대회 11.29~12.6 청두, 16팀→20팀, 2028 LA 올림픽 정식 종목 예정, 매치 3게임제·8게임 선취 방식. (서브 25개 중 14개 득점은 1곳만 → 미사용)
- 뉴시스 https://www.newsis.com/view/NISX20261129_0003887797 (11.29): 29일 청두 1조 1차전 크로아티아 8-6, 20개 팀 10개씩 2개 조, 각 조 상위 2팀 4강, 8게임 선취·매치 3게임제
- 뉴시스 https://www.newsis.com/view/NISX20261130_0003889007 (11.30, 기사 끝 단락): 크로아티아 8-6·영국 8-1 연파, 11.29~12.6 청두
- 뉴시스 https://www.newsis.com/view/NISX20261126_0003885270 (11.26): 2023·2024 중국에 밀려 준우승, 지난해 신유빈 부상 속 4위로 역대 최초 메달 실패, 중국 3회 모두 우승, 20개국, 임종훈-신유빈 혼복 세계 1위
- 데일리스포츠한국 https://www.dailysportshankook.co.kr/news/articleView.html?idxno=436002 : 2023·2024 준우승, 지난해 신유빈 부상 공백 속 4위, 2년 만의 메달 탈환, LA 올림픽 정식 종목 전초전
- 한스경제 http://www.hansbiz.co.kr/news/articleView.html?idxno=887852 : 지난해 신유빈 부상 공백 등으로 4위, 중국 3회 모두 우승 (교차 확인)
- 더핑퐁 http://www.thepingpong.co.kr/news/articleView.html?idxno=12904 (11.30): 영국전 세부 점수(신유빈 3-0 11-6 11-5 11-8) 교차 확인, 10개국 두 그룹 풀리그 뒤 1·2위 4강. **스웨덴전 8-2(3연승)·1일 오후 1시 중국전은 더핑퐁 1곳만이라 카드에 안 씀**
- **주의(검수·게시 시각):** 게시 시점엔 3차전(스웨덴, 더핑퐁 기준 8-2 승)과 1일 중국전이 이미 끝났을 수 있음. 카드는 "2연승을 거뒀어요"(과거 사실)로만 썼지만, 게시 전 최신 결과를 2곳에서 확인할 수 있으면 문구 갱신 권장

## A3 이현중 출처
- 연합뉴스 https://www.yna.co.kr/view/AKR20261130096600007 (11.30): 30일(한국시간) 사우전드 팜스 애크리슈어 아레나, 코첼라 밸리 레이커스전 29분여 16점 5리바운드, 3점슛 3개, 22일 산타크루즈전 4점으로 4경기 연속 두 자릿수 득점 중단 뒤 2경기 만, 123-127 패·3승4패, 브로니 24점 7어시스트 5리바운드, 브로니 NBA 7경기 총 19분
- 엑스포츠뉴스 https://www.xportsnews.com/article/2224572 (11.30): 연합 내용과 동일(일부 같은 문장). 독립성 약해 보조로만
- 뉴스핌 https://www.newspim.com/news/view/20261130000976 (11.30): 위 수치 동일 + 4파울 파울트러블로 후반 많이 못 뜀, 4쿼터 재투입
- OSEN http://www.osen.co.kr/article/G1112916807 : 16점 5리바운드 3어시스트 1블록, 4파울 파울트러블, 브로니 24점 5리바운드 7어시스트. (3점슛 3/6으로 적어 스타뉴스 3/8과 다름 → 시도 수는 미사용)
- 스타뉴스 https://www.starnewskorea.com/sports/2026/12/01/2026120107590583928 (12.01): 4점→16점 반등, 29분, 123-127, 3승4패, 22일 산타크루즈전 4점, 4경기 연속 두 자릿수 중단, 브로니 24점·NBA 7경기 19분. (35분·야투 1/6, 브로니 3점 3개, 중국 매체 반응은 1곳만 → 미사용)
- 파이낸셜뉴스 https://www.fnnews.com/news/202611301513289256 : 약 29분 16점 5리바운드, 3점 3개, 브로니 24점 7어시스트 5리바운드, NBA 7경기 19분
- 일간스포츠 https://isplus.com/article/view/isp202611300124 : 선발, 3점슛 3개 포함 16점 5리바운드 3어시스트 1블록, 브로니 24점. (2쿼터에만 3점 3개 등 쿼터별 내용은 1곳만 → 미사용)
- 참고: 기사들이 르브론 제임스 소속을 "필라델피아"로 표기. 카드에는 소속팀을 쓰지 않음
- 캡션 첫 문단은 뉴스 기반 이슈라 "검색어" 표현 없이 "오늘 아침 농구 팬들 사이에서 화제가 된 소식이에요."로 씀

## 사진 (모두 자료사진, trend/2026-12-01-pm/src/)
- a_shin_jeon.jpg (원본, 직접 미사용) → a_shin_face.jpg (A1 표지 원형 inset, 신유빈 얼굴만 자름): File:Jeon Ji-hee and Shin Yu-bin in 2023.jpg, Trainholic, CC BY-SA 4.0, Credit "Own work", https://commons.wikimedia.org/wiki/File:Jeon_Ji-hee_and_Shin_Yu-bin_in_2023.jpg . 2022 항저우 아시안게임(2023.10.2) 금메달 뒤 전지희·신유빈 하트 포즈. 원본은 뒤에 스폰서 백월 로고가 크게 보여 얼굴만 잘라 사용(잘린 판에도 'Games/Hangzhou' 글자 일부 보임). 오른쪽 인물이 신유빈(설명문 순서·얼굴 확인)
- a_racket.jpg (A1 표지 배경·2·3장 띠): File:Table tennis racket (51465161213).jpg, Jonas Perkuhn, CC0 1.0 (플리커 경유), https://commons.wikimedia.org/w/index.php?curid=189232334 . 나무 책상 위 빨간 러버 탁구 라켓. 손잡이에 작은 Butterfly 스티커(작게 보임)
- a_lee_crop.jpg (A2 표지·띠): File:Lee Hyun-jung (cropped).jpg, United States Naval Academy Photo Archive, 퍼블릭 도메인(미 정부 저작물), 원 출처 https://www.flickr.com/photos/unitedstatesnavalacademy/49032795258/ , https://commons.wikimedia.org/wiki/File:Lee_Hyun-jung_(cropped).jpg . 2019.11.7 데이비드슨대 농구팀 미 해군사관학교 방문, 헬기 안에 앉은 이현중(빨간 DAVIDSON 상의). 오른쪽 가장자리에 군인 뒷모습 일부. 설명문 자체엔 이름이 없고 파일명에만 있으나 데이비드슨대 소속 시기와 일치
- a_lee.jpg: 위 사진의 원본(잘리지 않은 판, 미사용)
- 검토 후 미사용·삭제: 플리커 "Women's World Cup Table Tennis"(cm.yong, CC BY 2.0) = 싱가포르 펑톈웨이 선수가 크게 나와 신유빈으로 오해될 수 있고 VW 로고가 커서 삭제. 위키 "신유빈 선수.jpg"(KTTL, CC BY 3.0)는 유튜브 중계 화면 캡처라 방송 캡처 금지 규정에 걸려 다운로드 안 함

## 테스트 렌더
- trend/_tmp_A 에서 render_trend.py 통과(2개), 글자 넘침 없음. A2 띠 사진 이마 잘림 → band_focus [0.45,0.13]로 고침. 확인 후 _tmp_A 삭제
- 환경 메모: 기본 python3(3.11)의 Pillow가 깨져 있어(`_imaging` import 오류) `python3.13 -I render_trend.py ...`로 렌더함
