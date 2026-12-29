# 극장 미리보기 — 강원·충청

공연자가 극장에 가기 전에 **온라인 리허설**을 하는 웹 도구 — 도착해서 당황하지 않게.
실제 극장의 공개 도면·기술자료·사진으로 무대·객석·배튼·조명 걸이를 3D로 세우고, 오브제를 올리고, 막을 걸고, 조명을 켜고, 객석을 채워 앉아 보고, 장면을 넘겨 본다.

**바로 써 보기: https://amomentlab.github.io/theater-preview-gangwon-chungcheong/** — 설치 없이 휴대폰·컴퓨터 브라우저에서 열린다. 만든 것은 그 브라우저에만 저장되고 어디로도 보내지 않는다.

**써 보고 의견 주세요:** [의견 보내기(GitHub 이슈)](https://github.com/amomentlab/theater-preview-gangwon-chungcheong/issues/new) — 틀린 극장 치수, 없는 극장·악기, 막힌 곳, 바라는 기능 무엇이든.

## 쓰는 법
첫 화면 **«우리 공연 올려 보기»** 를 누르면 다섯 화면이 차례로 묻는다: **극장 → 무대에 설 사람(배우·국악 편성) → 세트 크기 → 빛 → 확인.** 마지막에 «올려 보기»를 누르면 그대로 무대가 서고, 극장에 맞는지(양옆·뒤·위 여유)가 바로 나온다.
그 뒤로는 위쪽 다섯 단계 **1 극장 → 2 무대 → 3 조명 → 4 장면 → 5 점검** 에서 고친다. 처음이면 첫 화면의 «예시 공연»부터 본다.

### 만들어 보기
- **다르게 보기**(무대 오른쪽 아래) — 같은 무대를 대형·분위기·각도를 바꿔 여섯 안으로 보여 준다. 누르면 무대에 올라가고, 고르기 전에는 무대가 그대로다
- **대형**(2 무대) — 한 줄·사선·V자·반원·원진·을자진·오방진 등 14가지로 한 번에 세운다. «다음 장면으로 만들기»를 켜면 걸어서 바뀌는 장면이 된다. 진풀이 5종(원진·을자진·방울진·오방진·장사진)의 자리 모양은 [가정]
- **분위기**(3 조명) — 한낮·달밤·굿판·그림자 등 9가지 빛
- **대본에서 장면 나누기**(4 장면) — 대본을 붙여 넣으면 장면·대사·지문·등장인물로 나눈다. «1장»·«S#1»·«1-1»·«# 제목»·«프롤로그»에서 나누고, 대사는 «이름: 대사»로 읽는다. 대사 시간은 분당 300자 [가정]
- **장면판**(4 장면) — 장면마다 그림·대사·소리·메모. 인쇄/PDF
- **영상으로 저장**(4 장면) — 1080p·초당 30장 MP4. 가로·세로·정사각, 대사 자막, 넣어 둔 음악. 장면마다 각도를 기억시킬 수 있다
- **시안**(맨 위) — 무대를 통째로 40개까지 담아 두고 둘을 나란히 비교한다. 다른 시안·예시·파일을 열 때는 하던 작업이 저절로 담긴다(최근 20개). 이 브라우저에만 저장된다
- **네 자리에서 보기**(1 극장 ▸ 객석에 앉아 보기) — 앞·가운데·뒤·끝자리에서 동시에

### 함께 보기
- **공유**(맨 위 · 좁은 화면은 5 점검 맨 아래) — 무대·객석·평면·점검을 모은 그림 한 장, 보기 전용 링크(장면의 대사는 들어가고 대본 원문·시안·음악·연락처·장면판의 소리와 메모는 빠진다), 무대 파일
- **테크니컬 라이더**(더 보기) — 무대에서 자동으로 채운 한국어·영어 라이더. 워드/PDF

### 단계별로 자세히
- **1 극장** — 극장 선택 (처음엔 춘천문화예술회관 공연장이 열린다 · 목록에 없으면 «치수로 만들기»)
   - **이 공연을 다른 극장으로 옮기기** — 사람·세트·막·조명·장면을 통째로 옮기고 안 맞는 것을 알려 준다. «치수 그대로» / «무대에 맞춰»(간격만 줄임). «이 극장을 옮기기 전으로»로 되돌린다
- **2 무대 ▸ 사람·국악기·세트** 올리기 — 버튼 → 무대 클릭으로 놓고 끌어서 이동, R 돌리기, ⌘D(Ctrl+D) 복제, ⌘Z(Ctrl+Z)·«↶ 되돌리기». 놓은 것을 클릭하면 오른쪽 위 편집 카드
   - 배우: 키(1.0~2.1m)·성별·서기/앉기(책상다리)·옷 색
   - 국악기·전통 오브제·마이크 84종 + «편성 한 번에»(사물놀이 앉은반·판소리·산조·삼현육각·판굿 원진·**부채춤 군무**·**기악합주**). 부채춤은 대형을 바꾸며 춤추고 판굿은 원을 돌며 친다 — 평면도와 고른 사람은 «시작 자리»로 보인다. 움직임은 실제 안무·가락을 옮긴 것이 아니라 [가정]. 자료 `assets/gugak.json` (* = 치수 일부 추정)
   - 악기를 놓으면 **연주자가 바닥에 앉아 함께** 나온다(들고 치거나 메는 악기·큰 틀 북은 서서). 자리 = 방석 / 대나무 돗자리 / 의자, 연주자 없이 악기만 놓기도 된다
   - 병풍(산수·글씨·모란·십장생·일월오봉·책가도·묵죽·흰 무지), 2폭 가리개, 대발, 대자리·화문석·멍석
- **2 무대 ▸ 막·현수막** 무대미술 걸기(배튼 행잉) — 배경막·샤막·머리막·다리막·현수막·걸린 세트 판·매단 소품. 버튼 → 위에서 본 평면에서 배튼(파란 = 막·세트용, 주황 = 조명용) 클릭
   - 편집 카드: «내리기/끝까지 올리기», 아래 끝 높이, 크기, **그림 입히기**(도안·사진을 막에)
   - «끝까지 올리면 객석에서 보임/안 보임» — 가장 불리한 좌석의 눈에서 프로시니엄 윗선·머리막 아래 끝을 지나는 시선으로 계산(좌우는 무시)
   - 배튼 최고 높이는 자료가 없으면 «그리드 아래 1.2m» [가정]
- **3 조명** 켜 보기 — «기본 조명 자동 걸기»(무대 6구역 앞조명 + 뒷조명 3, 45°에 가까운 걸이 자동 선택) 또는 «+ 조명기 걸기»로 한 대씩. 종류·밝기·컬러 필터·포커스 → «공연처럼 보기». 빛 밝기는 화면용 상대값(조도 아님)
   - **워크 라이트**(L 키 · 무대 작업등)와 **객석등**(H 키)을 따로 켜고 끈다 · «공연처럼 보기» · 블랙아웃(B 키)
   - **무빙라이트 6대 걸기** → 모으기·부채꼴·좌우·원 그리기·물결·배우 따라가기·무늬·색·멈추기. 줌·포커스는 편집 카드에서
   - 팔로우 스팟 · 호리존트 · 헤이즈(빛줄기) · 주막 여닫기. 극장 보유 대수와 «보유보다 많이 걸었음» 경고(공개 장비 목록 기준, 분류 일부 [가정])
- **1 극장 ▸ 객석에 앉아 보기** 관객 채우기 — 관객 0~100%(앞줄부터 / 가운데부터 / 고르게). 객석 시점(3)에서 «이 자리 시야 재기» → 무대 바닥(배우 발)·얼굴 높이(1.5m) 표본 35점 중 몇 % 보이는지(앞사람 머리·단·난간·세트 가림 포함, 초록 = 보임 / 빨강 = 가림)
- **4 장면** 넘기기(큐) — 배우·세트 위치, 막 높이, 조명 밝기·색·포커스·줌·무늬·움직임, 워크 라이트·객석등, 주막을 «+ 지금 상태를 장면으로». «GO»(G 키)로 다음 장면까지 정한 초 동안 바뀐다. 장면은 자동저장·내보내기에 포함
   - 장면 사이에 서 있는 배우는 새 자리까지 **걸어서** 간다. 배우를 고르고 «길 찍기»로 지나갈 자리를 찍는다. 너무 빠르거나, 부딪히거나, 무대 밖이면 ⚠️ 가 뜬다
   - **이어서 보기**(P 키) — 처음부터 끝까지 시간대로 돌려 전체 길이를 본다. «음악 넣기» 뒤 «GO 찍기»를 누르고 들으면서 G 를 누르면 장면 길이가 음악에 맞춰진다(음악 파일은 이 브라우저에만 저장, 내보내기에 안 들어감)
- **5 점검** 내 공연에 맞나? — 세트 크기·필요 객석·조명 대수·매달 높이 → 극장별 ✅/⚠️/⛔ + 여유 치수 + 비교표 · **무대 마킹표**(바닥에 테이프 붙일 모서리 좌표와 축척 도면, A4·A3 인쇄)
- **1 극장 ▸ 도면 깔기**(고급): 도면 이미지 → 두 점 축척 → 무대 중앙 찍기
- 화면 아래 보기 단추: 평면(1) · 3D(2) · 객석 시점(3) · 걸어보기(4, W·A·S·D) · 객석 시점 빠른 버튼(맨 앞 가운데·한가운데·맨 뒤·앞쪽 맨 끝·2층 맨 앞)

## 실행
정적 파일이다. 아무 정적 호스팅(GitHub Pages 등)에 폴더째 올리거나, 로컬에서 `열기.command`(맥) 또는
`python3 -m http.server` 후 `http://localhost:8000/index.html`. (GLB 를 읽으므로 `file://` 로 직접 열면 극장 모델이 안 뜬다)

## 극장 (89곳 — 강원 28 · 대전 16 · 세종 2 · 충북 14 · 충남 29)
좌석 = 모델 좌석(공식 좌석) · 가정 = 공개 자료에 없어 [가정]으로 둔 값의 수 · 조사 노트 `venues/<id>/조사.md`. 공개 도면·기술자료·사진으로 세운 것이라 실제와 다를 수 있다 — 대관 전 극장 기술팀과 확인한다.
다른 지역: [서울·경기·인천](https://amomentlab.github.io/theater-preview/) · [대구·경상·부산·울산](https://amomentlab.github.io/theater-preview-yeongnam/) · [전라·광주](https://amomentlab.github.io/theater-preview-honam/) · [제주](https://amomentlab.github.io/theater-preview-jeju/)

### 강원 (28곳)
- 강릉단오제전수교육관 공연장 (Gangneung Danoje Training Center) · 강릉시 — 좌석 459석(공식 459) · 가정 13건 · `gangneung_danoje`
- 강릉아트센터 사임당홀 (Saimdang Hall) · 강릉시 — 좌석 972석(공식 972) · 가정 18건 · `gangneung_arts`
- 강릉아트센터 소공연장 (Small Hall) · 강릉시 — 좌석 385석(공식 385) · 가정 8건 · `gangneung_arts_small`
- 강원대학교 강릉캠퍼스 해람문화관 · 강릉시 — 좌석 988석(공식 988) · 가정 49건 · `gangneung_gwnu_haeram`
- 동해문화예술회관 대공연장 (Donghae Culture & Art Center) · 동해시 — 좌석 573석(공식 573) · 가정 23건 · `donghae_arts`
- 삼척문화예술회관 대공연장 (Samcheok Culture & Arts Center Grand Hall) · 삼척시 — 좌석 932석(공식 932) · 가정 15건 · `samcheok_arts_grand`
- 삼척문화예술회관 소공연장 (Samcheok Arts Center Small Hall) · 삼척시 — 좌석 234석(공식 237) · 가정 15건 · `samcheok_arts_small`
- 속초문화예술회관 대공연장 · 속초시 — 좌석 580석(공식 579) · 가정 7건 · `sokcho_arts`
- 영월문화예술회관 공연장 (Yeongwol Arts Center Hall) · 영월군 — 좌석 394석(공식 394) · 가정 46건 · `yeongwol_arts`
- 원주 백운아트홀 (Baekun Art Hall) · 원주시 — 좌석 962석(공식 962) · 가정 52건 · `wonju_baekun`
- 원주교육문화관 대강당 (Wonju Education & Culture Center Hall) · 원주시 — 좌석 289석(공식 289) · 가정 9건 · `wonju_ecc`
- 치악예술관 (Chiak Arts Hall) · 원주시 — 좌석 606석(공식 606) · 가정 10건 · `wonju_chiak`
- 하늘내린센터 대공연장 (Haneulnaerin Center Main Hall) · 인제군 — 좌석 663석(공식 663) · 가정 13건 · `inje_haneulnaerin`
- 정선문화예술회관 공연장 (Jeongseon Culture & Arts Center Concert Hall) · 정선군 — 좌석 418석(공식 418) · 가정 14건 · `jeongseon_arts`
- 정선아리랑센터 아리랑홀 (Jeongseon Arirang Center Arirang Hall) · 정선군 — 좌석 612석(공식 612) · 가정 11건 · `jeongseon_arirang`
- 화강문화센터 공연장 (Cheorwon Hwagang Culture Center Hall) · 철원군 — 좌석 348석(공식 348) · 가정 16건 · `cheorwon_hwagang`
- 강원대학교 백령아트센터 (Baekryeong Art Center) · 춘천시 — 좌석 1600석(공식 1600) · 가정 17건 · `chuncheon_baekryeong`
- 축제극장 몸짓 (Festival Theater MIME) · 춘천시 — 좌석 124석(공식 124) · 가정 5건 · `chuncheon_mime`
- 춘천교육문화관 공연장 (Chuncheon Education & Culture Center Hall) · 춘천시 — 좌석 489석(공식 480) · 가정 11건 · `chuncheon_ecc`
- 춘천문화예술회관 공연장 (Chuncheon Arts Center) · 춘천시 — 좌석 940석(공식 940) · 가정 17건 · `chuncheon_arts`
- 춘천인형극장 대극장 (Chuncheon Puppet Theater) · 춘천시 — 좌석 485석(공식 485) · 가정 14건 · `chuncheon_puppet`
- 한림대학교 일송아트홀 · 춘천시 — 좌석 768석(공식 780) · 가정 15건 · `chuncheon_hallym_ilsong`
- 태백문화예술회관 대공연장 (Taebaek Culture & Arts Center Grand Theater) · 태백시 — 좌석 768석(공식 768) · 가정 18건 · `taebaek_arts_grand`
- 태백문화예술회관 소공연장 (Taebaek Arts Center Small Hall) · 태백시 — 좌석 200석(공식 203) · 가정 13건 · `taebaek_arts_small`
- 홍천문화예술회관 공연장 (Hongcheon Culture & Arts Center Theater) · 홍천군 — 좌석 494석(공식 497) · 가정 14건 · `hongcheon_arts`
- 화천문화예술회관 대공연장 (Hwacheon Culture & Arts Center Grand Hall) · 화천군 — 좌석 493석(공식 493) · 가정 17건 · `hwacheon_arts`
- 횡성문화예술회관 대공연장 (Hoengseong Culture & Arts Center Grand Hall) · 횡성군 — 좌석 660석(공식 660) · 가정 26건 · `hoengseong_arts_grand`
- 횡성문화예술회관 소공연장 (Hoengseong Culture & Arts Center Small Hall) · 횡성군 — 좌석 80석(공식 80) · 가정 8건 · `hoengseong_arts_small`

### 대전 (16곳)
- 대전청소년위캔센터 대강당 (Daejeon Youth WeCan Center Auditorium) · 동구 — 좌석 402석(공식 402) · 가정 7건 · `wecan_center_hall`
- 우송예술회관 대극장 (Woosong Arts Center) · 동구 — 좌석 1189석(공식 1189) · 가정 33건 · `woosong_arts_hall`
- 대전 서구 관저문예회관 공연장 (Daejeon Seogu Gwanjeo Culture & Art Center) · 서구 — 좌석 254석(공식 254) · 가정 8건 · `gwanjeo_munye`
- 대전서구문화원 아트홀 (Daejeon Seo-gu Cultural Center Art Hall) · 서구 — 좌석 265석(공식 269) · 가정 28건 · `djseogu_arthall`
- 대전시립연정국악원 작은마당 (Yeonjeong Gugak Center Small Hall) · 서구 — 좌석 338석(공식 338) · 가정 9건 · `yeonjeong_jageunmadang`
- 대전시립연정국악원 큰마당 (Yeonjeong Gugak Center Main Hall) · 서구 — 좌석 750석(공식 750) · 가정 8건 · `yeonjeong_keunmadang`
- 대전예술의전당 아트홀 (Daejeon Arts Center Art Hall) · 서구 — 좌석 1546석(공식 1546) · 가정 8건 · `djac_art`
- 대전예술의전당 앙상블홀 (Daejeon Arts Center Ensemble Hall) · 서구 — 좌석 643석(공식 643) · 가정 7건 · `djac_ensemble`
- 평송청소년문화센터 어울림홀(소극장) · 서구 — 좌석 313석(공식 317) · 가정 4건 · `pyeongsong_eoullim`
- 평송청소년문화센터 평송홀(대극장) · 서구 — 좌석 792석(공식 799) · 가정 7건 · `pyeongsong_hall`
- 충남대 정심화국제문화회관 백마홀 (CNU Baekma Hall) · 유성구 — 좌석 450석(공식 450) · 가정 11건 · `cnu_baekma_hall`
- 충남대 정심화국제문화회관 정심화홀 (CNU Jeongsimhwa Hall) · 유성구 — 좌석 1817석(공식 1817) · 가정 11건 · `cnu_jeongsimhwa_hall`
- 한밭대학교 아트홀 (Hanbat National University Art Hall) · 유성구 — 좌석 893석(공식 899) · 가정 28건 · `hanbat_arthall`
- 대전예술가의집 누리홀 (Daejeon Artist House Nuri Hall) · 중구 — 좌석 140석(공식 140) · 가정 4건 · `dcaf_nurihall`
- 대전중구문화원 뿌리홀 (Daejeon Junggu Cultural Center Ppuri Hall) · 중구 — 좌석 132석(공식 132) · 가정 6건 · `djjunggu_ppurihall`
- 대전평생학습관 어울림홀 · 중구 — 좌석 592석(공식 598) · 가정 6건 · `dllc_eoullimhall`

### 세종 (2곳)
- 세종문화예술회관 공연장 (Sejong Culture & Arts Center) — 좌석 824석(공식 830) · 가정 6건 · `sejong_munye`
- 세종예술의전당 (Sejong Art Center) — 좌석 1063석(공식 1063) · 가정 10건 · `sejong_artcenter`

### 충북 (14곳)
- 단양군 문화예술회관 공연장 · 단양군 — 좌석 638석(공식 645) · 가정 27건 · `danyang_arts`
- 옥천문화예술회관 공연장 (Okcheon Arts Center) · 옥천군 — 좌석 481석(공식 478) · 가정 7건 · `okcheon_arts`
- 음성문화예술회관 대공연장 · 음성군 — 좌석 600석(공식 600) · 가정 18건 · `eumseong_arts`
- 제천예술의전당 대공연장 (Jecheon Arts Center Main Hall) · 제천시 — 좌석 791석(공식 799) · 가정 6건 · `jecheon_arts_grand`
- 증평문화회관 공연장 · 증평군 — 좌석 492석(공식 492) · 가정 6건 · `jeungpyeong_civic`
- 진천 화랑관 공연장(다목적경기장) · 진천군 — 좌석 420석(공식 420) · 가정 2건 · `jincheon_hwarang`
- 진천예술의전당 진아트홀 · 진천군 — 좌석 493석(공식 499) · 가정 21건 · `jincheon_arts_jinarthall`
- CJB미디어센터 에덴아트홀 · 청주시 — 좌석 1006석(공식 1006) · 가정 35건 · `cheongju_cjb`
- MBC충북 다목적스튜디오 (아이홀) · 청주시 — 좌석 309석(공식 309) · 가정 110건 · `cheongju_mbc_ihall`
- 청주아트홀 (Cheongju Art Hall) · 청주시 — 좌석 701석(공식 710) · 가정 2건 · `cheongju_arthall`
- 청주예술의전당 대공연장 (Cheongju Arts Center Main Hall) · 청주시 — 좌석 1493석(공식 1493) · 가정 7건 · `cheongju_arts_grand`
- 청주예술의전당 소공연장 (Cheongju Arts Center Small Hall) · 청주시 — 좌석 206석(공식 206) · 가정 1건 · `cheongju_arts_small`
- 충청북도학생교육문화원 대공연장 · 청주시 — 좌석 1032석(공식 1053) · 가정 5건 · `cbec_grand`
- 충주문화회관 대공연장 · 충주시 — 좌석 889석(공식 889) · 가정 27건 · `chungju_culture`

### 충남 (29곳)
- 계룡문화예술의전당 대공연장 (Gyeryong Arts Center Grand Hall) · 계룡시 — 좌석 718석(공식 718) · 가정 25건 · `gyeryong_arts_grand`
- 공주문예회관 대공연장 (Gongju Culture & Arts Center Grand Hall) · 공주시 — 좌석 629석(공식 629) · 가정 8건 · `gongju_munye_grand`
- 공주문예회관 소공연장 (Gongju Culture and Arts Center Small Hall) · 공주시 — 좌석 106석(공식 106) · 가정 12건 · `gongju_munye_small`
- 금산다락원 생명의집 대공연장 (Geumsan Daragwon Grand Hall) · 금산군 — 좌석 704석(공식 704) · 가정 19건 · `geumsan_daragwon_grand`
- 논산아트센터 대공연장 (Nonsan Arts Center Grand Hall) · 논산시 — 좌석 560석(공식 560) · 가정 19건 · `nonsan_artcenter_grand`
- 논산아트센터 소공연장 (Nonsan Art Center Small Hall) · 논산시 — 좌석 169석(공식 169) · 가정 13건 · `nonsan_artcenter_small`
- 당진문예의전당 대공연장 (Dangjin Culture & Art Center Grand Hall) · 당진시 — 좌석 1001석(공식 1001) · 가정 20건 · `dangjin_munye_grand`
- 당진문예의전당 블랙박스공연장 (Dangjin Culture & Art Center Black Box) · 당진시 — 좌석 125석(공식 125) · 가정 14건 · `dangjin_munye_blackbox`
- 당진문예의전당 소공연장 (Dangjin Culture & Art Center Small Hall) · 당진시 — 좌석 300석(공식 300) · 가정 37건 · `dangjin_munye_small`
- 보령문화예술회관 대공연장 (Boryeong Culture & Art Center Grand Hall) · 보령시 — 좌석 715석(공식 715) · 가정 31건 · `boryeong_munye_grand`
- 보령문화예술회관 소공연장 (Boryeong Arts Center Small Hall) · 보령시 — 좌석 161석(공식 161) · 가정 20건 · `boryeong_munye_small`
- 서산시문화회관 대공연장 (Seosan City Cultural Center Grand Hall) · 서산시 — 좌석 601석(공식 601) · 가정 35건 · `seosan_munhwa_grand`
- 서산시문화회관 소공연장 (Seosan City Cultural Center Small Hall) · 서산시 — 좌석 108석(공식 108) · 가정 13건 · `seosan_munhwa_small`
- 도고아트홀 (Dogo Art Hall) · 아산시 — 좌석 172석(공식 169) · 가정 30건 · `dogo_arthall`
- 아산시 평생학습관 아산아트홀 (Asan Art Hall) · 아산시 — 좌석 509석(공식 509) · 가정 18건 · `asan_lifelong_theater`
- 아산시청 시민홀 (Asan City Hall Civic Hall) · 아산시 — 좌석 449석(공식 452) · 가정 20건 · `asan_city_civic_hall`
- 예산군문예회관 공연장 (Yesan-gun Culture & Arts Center) · 예산군 — 좌석 512석(공식 512) · 가정 20건 · `yesan_munye`
- 충청남도 문화예술회관 (Chungnam Arts Center) · 예산군 — 좌석 836석(공식 836) · 가정 8건 · `chungnam_arts_hall`
- 천안시 성환문화회관 대공연장 (Seonghwan Cultural Center Grand Hall) · 천안시 — 좌석 654석(공식 654) · 가정 6건 · `cheonan_seonghwan_grand`
- 천안시 성환문화회관 소공연장 (Seonghwan Cultural Center Small Hall) · 천안시 — 좌석 186석(공식 186) · 가정 6건 · `cheonan_seonghwan_small`
- 천안어린이꿈누리터 꿈누리대공연장 (Cheonan Children Dreamnuri Grand Theater) · 천안시 — 좌석 293석(공식 296) · 가정 34건 · `cheonan_dreamnuri_grand`
- 천안어린이꿈누리터 자유소극장 (Cheonan Children Dreamnuri Small Theater) · 천안시 — 좌석 100석(공식 100) · 가정 18건 · `cheonan_dreamnuri_small`
- 천안예술의전당 대공연장 (Cheonan Arts Center Grand Theater) · 천안시 — 좌석 1642석(공식 1642) · 가정 9건 · `cheonan_arts_grand`
- 천안예술의전당 소공연장 (Cheonan Arts Center Small Theater) · 천안시 — 좌석 443석(공식 443) · 가정 8건 · `cheonan_arts_small`
- 충남학생교육문화원 대공연장 (Chungnam Student Education Culture Center Grand Hall) · 천안시 — 좌석 936석(공식 934) · 가정 35건 · `chsl_grand`
- 충남학생교육문화원 소공연장 (Chungnam Student Education Culture Center Small Hall) · 천안시 — 좌석 247석(공식 247) · 가정 28건 · `chsl_small`
- 청양문화예술회관 대공연장 (Cheongyang Culture & Arts Center Grand Hall) · 청양군 — 좌석 642석(공식 642) · 가정 43건 · `cheongyang_munye_grand`
- 태안군문화예술회관 대공연장 (Taean-gun Culture & Arts Center Grand Hall) · 태안군 — 좌석 687석(공식 687) · 가정 23건 · `taean_munye`
- 홍주문화회관 대공연장 (Hongju Culture Center Grand Hall) · 홍성군 — 좌석 621석(공식 621) · 가정 22건 · `hongju_munhwa_grand`


## ⚠️ 고지
- 모델은 **실측이 아니다.** 공개 자료로 만든 추정 모델이며, 화면의 **(가정)·\*** 는 출처 없는 추정치다.
- 대관 결정 전 반드시 극장 대관·기술 담당에게 최신 도면·장비 목록을 받아 확인할 것.
- 극장 이름·자료의 권리는 각 극장에 있다. 이 도구는 비공식이며 극장과 무관하다.

## 출처·라이선스
- **코드**(index.html 등): MIT — `LICENSE`
- **직접 만든 모델·극장 모델·그림**: CC BY 4.0 — `LICENSE-ASSETS.md`. **AI로 만든 에셋은 예외**(아래 표시한 것): 이 앱과 함께 쓰는 것만 허용, AI 학습에 쓰기 금지
- 텍스처: Poly Haven·ambientCG — CC0 (`textures/CREDITS.md`). **예외: CGV 6관 모델 내장 이미지는 제작자가 Higgsfield 로 생성한 AI 이미지, 좌석은 Meshy 생성 메시 (CC0 아님)**
- 국악기·오브제 모델: 직접 제작(블렌더). **탈 3종·어·나각 모델과 병풍(글씨 제외)·북 용 그림은 AI 생성(Higgsfield) — 실존 유물의 복제가 아님, CC0 아님**
- 공연자 모델 5종: **AI 생성(참고 그림 Higgsfield, 입체 Meshy) 뒤 블렌더에서 뼈대 작업 — 실존 인물이 아님, CC0 아님.** 복색 세부와 장단 움직임은 가정
- 3D 라이브러리: three.js r160 (MIT, `vendor/three/LICENSE`) — 묶음에 포함, 인터넷 없이 동작
- 극장 자료: 각 극장 공식 기술자료·도면(대관 안내 공개본), 공식 사진 — `venues/<극장>/조사.md` 에 항목별 출처
- 품질 기준·검증 기록은 공개 저장소에 넣지 않았다(내부 작업 문서)
