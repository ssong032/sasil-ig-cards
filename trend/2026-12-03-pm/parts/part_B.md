# part_B 조사 노트 (2026-12-03 오후 회차)
- 실제 검색: 구글 뉴스 RSS 3회, WebSearch 5회, 기사 WebFetch 10회(1회는 검색 페이지라 무효), Commons API 4회(1회 429), 다운로드 약 8회(429 재시도 포함).
- 중복 확인: trend/*/issues.json 에 젠슨 황은 11.25-pm "필라델피아 반도체 지수"(복귀 소식 주가)만 있어 다른 사건. 바르사-아틀레티코, 박보검은 없음.
- 시험 렌더링: /tmp/w/rr_B/2026-12-03-pm 에서 성공. 프로젝트 폴더에는 카드 이미지 없음. src 에는 b_ 파일 4개만 추가(c_ 파일은 다른 팀 것).
- 뺀 이슈 없음.

## 중요 정정 (팀 지시와 다른 점)
- 젠슨 황 청문회는 "상원"이 아니라 **미 하원 외교위원회·중국특별위원회 공동 비공개(속기록 면담) 청문회**(경향, 아시아경제 기준). 상원 은행위 공개 청문회는 3일 예정(아시아경제). 카드에 이대로 반영.
- 날짜는 경향 "12월 1일(현지)", 아시아경제(블룸버그) "2일(현지)"로 엇갈려 날짜는 쓰지 않음.
- 라리가 승점차: 지시문 6점차는 2위 레알 마드리드(36점)와의 차이(바르사 42점). 아틀레티코(34점, 3위)와는 8점 차. 카드는 "2위와 6점 차"로 정확히 표기. 라운드 번호는 매체마다 달라(15/23) 쓰지 않음. 하피냐 PK 시각도 26/27분으로 엇갈려 "전반"으로만 표기.

## 1. 젠슨 황 청문회 (B1)
- https://khan.co.kr/article/202612022135001 (경향) 하원 외교위·중국특위 공동, 비공개 약 12시간, 믹스 간사 발표: 선서 하에 일부 우회 반출 인정, 이전 부인에서 변화, 백악관 지침 전달(믹스 주장), AP: 반드시 엔비디아 제품은 아닐 수 있다고 언급
- https://view.asiae.co.kr/article/2026120308232526860 (아시아경제) 황의 반론(법 준수, 고의 반출 없다 주장), 3일 상원 은행위 공개 청문회 예정
- https://nocutnews.co.kr/news/6616257 (노컷뉴스), https://m.news.nate.com/view/20261203n03916 (네이트, 본문 일부 깨짐) 제목·요지 확인
- 쓰지 않은 것: 백악관 연회장 기부·H200 허용 주장(정치 공방 소지), 메가스피드·앨리스 황 의혹, 루비오·러트닉 발언, 주가 움직임(기사에 없음). 주가 문구: 주가 영향 다루지 않음 + "정보 제공용이며 투자 권유가 아니에요." 포함.
- 사진: b_nvidia.jpg "NVIDIA Headquarters.jpg", Coolcaesar, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:NVIDIA_Headquarters.jpg (Read 확인, 본사 건물, 입구 간판에 로고 작게)

## 2. fc barcelona vs atlético madrid standings (B2)
- https://sports.khan.co.kr/article/202612030727013 (스포츠경향) 3일 캄프 누, 하피냐 PK, 야말 후반 5분, 데이비드 후반 43분, 골대 2회, 승점 42/34
- https://news1.kr/sports/overseas-soccer/6374177 (뉴스1) 이강인 선발 53분 슈팅 0, 골대 2회, 3위 8점 차
- https://www.dailysportshankook.co.kr/news/articleView.html?idxno=436247 (데일리스포츠한국) 득점 시간, 승점
- 연합뉴스 제목/요지(WebSearch 요약, 네이트 재게재): 레알 36점 2위, 11월 9일 홈 1-2 패, 3패 중 2패가 바르사전
- 쓰지 않은 것: 교체 시각(후반 7/8분 엇갈림), 평점, 우승 가능성 희박 평가(풋볼리스트 의견).
- 사진(자료사진): b_campnou_in.jpg "Camp Nou - Interior (2005).jpg", Mutari, Public domain; b_campnou.jpg "Camp Nou aerial (cropped).jpg", Oh-Barcelona.com, CC BY 2.0. https://commons.wikimedia.org/wiki/File:Camp_Nou_-_Interior_(2005).jpg , https://commons.wikimedia.org/wiki/File:Camp_Nou_aerial_(cropped).jpg (둘 다 Read 확인). 광고판에 선수 얼굴이 크게 나온 "Barcelona BW 2019" 사진은 제외.

## 3. 박보검 (B3)
- https://www.spotvnews.co.kr/news/articleView.html?idxno=1023016 (스포티비뉴스) 2일 공식 X, 개인정보 보호법 제17·18·59·70·71조, 형사처벌 대상, 사기죄, "즉시 중단하시기 바랍니다" 전문
- https://biz.heraldcorp.com/article/10956759 (헤럴드경제) 연예인 항공편 정보 편도 500원·왕복 1000원 거래(일반 현황, 박보검 건 가격 아님), 소속사 입장문 아닌 본인 계정
- https://biz.heraldcorp.com/article/10957212 , https://isplus.com/article/view/isp202612020190 , https://www.fnnews.com/news/202612021642029293 (WebSearch 요약) 같은 날 오전 X에 박보검 입출국 항공편·숙소 정보를 안내한다며 메시지를 보내라는 판매 글 2건, 박보검이 인용해 경고, 판매 글은 이후 삭제
- 연합·SBS·중앙·뉴시스·YTN·뉴스1 은 제목 수준으로 확인(RSS 제목).
- 쓰지 않은 것: 판매자 신원(미확인), 가격(박보검 건은 미보도), 과거 하이브·경찰 사례, 보검 매직컬2 등 출연작.
- 사진: 박보검 본인 사진은 Commons에 Dyson 광고·타이완 매장·소속 아닌 매체 촬영본뿐이라 출처 불분명/상업 홍보물로 판단해 제외. b_incheon.jpg "Incheon International Airport Terminal 1 Departure.jpg", Arne Müseler, CC BY-SA 3.0 de, https://commons.wikimedia.org/wiki/File:Incheon_International_Airport_Terminal_1_Departure.jpg (Read 확인, 출국장 내부, 이용객 작게)
