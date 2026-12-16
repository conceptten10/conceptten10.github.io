# 알짜 체험단 & 쿠팡 특가 모음 (alzza-hub)

스레드 **[@concept_ten10](https://www.threads.com/@concept_ten10)** 프로필 링크용 정적 랜딩페이지.
GitHub Pages로 배포되며, 매일 오전 10시 정기 작업이 이 저장소의 카드 목록을 갱신한다.

- 배포 주소: <https://conceptten10.github.io/>
- 저장소: `conceptten10/conceptten10.github.io` (Public, `main`)
- 빌드 과정 없음. `index.html` 하나에 CSS·JS까지 들어 있다. (Jekyll 비활성: `.nojekyll`)

## 구조

```
index.html            페이지 본문 (CSS·필터 스크립트 인라인)
assets/img/*.jpg      상품 썸네일 500×500
.nojekyll             GitHub Pages의 Jekyll 처리 끄기
```

페이지는 세 섹션이다.

| 섹션 | id | 구성 |
| --- | --- | --- |
| 무료 체험단 | `#trials` | 플랫폼 탭(전체/11번가/롯데ON/SSG닷컴/무신사/퀘이사존) + 정렬(기본순/마감 임박순) + 플랫폼별 그룹 |
| 무료 경품 이벤트 | `#events` | 분류 탭(전체/IT·가전/공공·지자체/쇼핑몰) + 정렬(기본순/마감 임박순) + 분류별 그룹 |
| 쿠팡·공식몰 특가 | `#coupang` | **2단 필터** — ① 분류(전체/초특가 50%+/인기 트렌드/공식몰·비주류) ② 제품군(전체/IT·가전/식품·음료/생활·주방/뷰티·케어/육아·기타) + 정렬(기본순/할인율순/낮은 가격순) + 평면 카드 목록(기본 = 할인율 내림차순) |

### 2026-12-16 구조 리뉴얼 (모바일 스크롤 효율화)

- 위 세 섹션은 이제 **상단 메인 탭**(`#mainTabs`: 🎁 무료 체험단 / 🎯 무료 경품 / 🔥 쿠팡 특가) 안에 들어 있고, 한 번에 한 탭만 보인다.
- 해시 딥링크: `#deals`·`#coupang` → 쿠팡 특가, `#events` → 무료 경품, `#trials`·해시 없음 → 무료 체험단. `DOMContentLoaded`와 `hashchange` 모두에서 탭이 바뀐다.
- 각 탭은 처음 **9개**만 보이고 `더보기 (나머지 N개)` 버튼으로 펼친다. 필터·정렬을 바꾸면 다시 9개로 접힌다.
- 맨 위 `#picks`(🔥 오늘의 핵심 픽)는 스크립트가 카드에서 **오늘 마감 체험단·경품 / 쿠팡 최대 할인·최대 절약** 4개를 골라 채운다.
- 메인 탭·섹션·카테고리 탭의 **모든 건수와 집계 바 숫자, 자정 카운트다운은 페이지 스크립트가 카드에서 다시 계산**한다. 정기 갱신 때 카드 블록만 교체하면 화면 숫자는 자동으로 맞는다(카드에 `D-N` 배지와 `약 N:1` 문구를 남길 것).
- `.sec-head .count`·탭 안 `<span class="n">`·`.gmeta` 문구는 정적 값이라 갱신 시 함께 고치는 편이 좋다(스크립트가 실행 시 다시 계산하므로 화면에는 최신 값이 나온다).

## 자동 갱신 규칙 (정기 작업용)

`index.html` 안의 두 블록만 통째로 교체한다. 나머지 머리말·푸터·문구는 건드리지 않는다.

| 블록 | 마커 | 내용 |
| --- | --- | --- |
| 무료 체험단 | `<!-- TRIALS_START -->` … `<!-- TRIALS_END -->` | 플랫폼별 `<div class="group" data-cat="…">` 묶음 |
| 무료 경품 이벤트 | `<!-- EVENTS_START -->` … `<!-- EVENTS_END -->` | 분류별 `<div class="group" data-cat="…">` 묶음 (정기 작업은 건드리지 않고, 이벤트를 새로 모을 때만 수동 교체) |
| 쿠팡 | `<!-- DEALS_START -->` … `<!-- DEALS_END -->` | 평면 카드 목록(`<div class="list" id="cpList">`, 할인율 내림차순) |

체험단의 `data-cat` 은 탭 버튼의 `data-filter` 값과 같아야 필터가 동작한다. (`11st` · `ssg` · `lotteon` · `musinsa`, 전체는 `all`)
경품 이벤트의 `data-cat` 도 같은 규칙이다. (`itev` · `govev` · `shopev`, 전체는 `all`)
쿠팡 카드는 `data-deal`(공백으로 여러 개: `hot` `trend`) · `data-group`(하나: `it` `food` `life` `beauty` `baby`)를 쓰고,
두 줄 필터는 각각 독립 상태(`deal`, `group`)로 조합해 걸러낸다. `hot` 은 할인율 50% 이상.

**공식몰·비주류 카드 (2026-12-16 추가)**: 쿠팡 파트너스가 아닌 브랜드 공식몰·비주류몰 초특가는
`data-deal="official"` 하나만 주고(쿠팡 필터인 `hot`·`trend`를 붙이지 않는다 — 섞이지 않게 분리),
카드에 `class="item official"`, 배지 `<span class="badge official">브랜드 공식몰 · 93%↓</span>` +
`<span class="badge deal">공식몰·비주류</span>`, 링크는 `rel="noopener"`(sponsored 금지),
조건 줄(`.meta`·`.cond`)에 입장코드·배송비·유통기한·기간·교환·환불 조건을 적는다.
분류 탭의 `공식몰·비주류` 칩(`data-filter="official"`)은 이 토큰을 센다.

갱신할 때 함께 고칠 곳:

- 머리말 `.stamp` 의 `최종 업데이트 YYYY-MM-DD`
- 각 섹션 제목 옆 `.count` 건수 (`8건`, `13건`)- 탭 버튼 안 `<span class="n">` 숫자 (전체 = 그룹별 카드 합계)
- 그룹 머리 `.gmeta` 문구(건수·응모 방식)와 `.sec-note` 기준일

### 경품 이벤트 카드 형식

```html
<a class="item" href="주최 기관 응모 링크" target="_blank" rel="noopener">
  <span class="thumb ev ev-it">맥북<br>네오</span>
  <div class="body">
    <h3 class="title">에너지정책소통센터·E2U 퀴즈 이벤트 — 맥북 네오 256GB</h3>
    <div class="badges">
      <span class="badge evt">경품 이벤트</span>
      <span class="badge free">0원 응모</span>
      <span class="badge dday">D-6</span>
      <span class="badge count">313명</span>
    </div>
    <div class="meta">경품 <b>맥북 네오 256GB 1명 · 에어팟 프로 3세대 2명 · …</b></div>
    <div class="meta">응모 11/12~12/17 · 발표 12/18</div>
    <div class="cond">{참여 방법 · 계정 필요 여부}</div>
    <span class="go">이벤트 응모</span>
  </div>
</a>
```

- 썸네일은 이미지 파일 대신 **경품 타일**(`span.thumb.ev` + 색상 클래스)을 쓴다.
  색상: `ev-it`(IT·가전, 파랑) · `ev-brand`(브랜드, 보라) · `ev-gov`(공공·지자체, 초록) · `ev-gift`(상품권·선물, 주황)
- 타일 문구는 **핵심 경품을 두 줄**로 (예: `맥북<br>네오`). 사진·포스터를 따로 저장하지 않는다.
- 첫 카드에만 `class="item pick"` 과 `<span class="pick-tag">오늘의 1픽</span>`
- **마감 전이고 실제 응모 링크가 열리는 건만 넣는다.** 가입·본인인증이 필수인 건은 제외하고,
  구글·유튜브 계정 정도만 필요한 건은 `cond` 에 그대로 적는다.
  기간·경품·발표일은 주최 기관 공지에서 확인한 값만 적고, 확인한 날짜를 `.sec-note` 에 남긴다.

### 체험단 그룹 형식

```html
<div class="group" data-cat="11st">
  <div class="group-head"><span class="pdot p11st"></span><span class="gname">11번가 체험단</span><span class="gmeta">6건 · 상품평 리뷰</span></div>
  <div class="list">
    <a class="item" href="신청 링크" target="_blank" rel="noopener">
      <img class="thumb" src="assets/img/…jpg" alt="상품명" loading="lazy" width="84" height="84">
      <div class="body">
        <h3 class="title">상품명</h3>
        <div class="badges">
          <span class="badge p11st">11번가</span>
          <span class="badge free">0원 무료</span>
          <span class="badge dday">D-{n}</span>
          <span class="badge count">{n}명 모집</span>
        </div>
        <div class="meta">제공 <b>제공 내역·가액</b> · {마감일} 마감 · 발표 {발표일}</div>
        <div class="meta">{n}명 신청 · 약 <b>{경쟁률}:1</b></div>
        <div class="cond">{참여 조건 · 블로그 필요 여부}</div>
        <span class="go">체험단 신청</span>
      </div>
    </a>
  </div>
</div>
```

- 플랫폼 배지 클래스: `p11st` · `pssg` · `plotte` (그룹 머리의 `pdot` 도 같은 접미사)
- 첫 카드에만 `class="item pick"` 과 `<span class="pick-tag">오늘의 1픽</span>`
- **실제 신청 가능함이 확인된 건만 넣는다.** 마감·종료·확인 불가 건은 넣지 않는다.
  확인한 날짜와 신청 인원을 `meta` 에 적는다.

### 플랫폼별 확인 경로

| 플랫폼 | 목록 | 링크 형식 |
| --- | --- | --- |
| 11번가 | <https://m.11st.co.kr/trials> (상품 상세에서 마감·발표·모집·신청 수 확인) | `https://m.11st.co.kr/trials/products/{상품번호}?epgPrdSeqs={회차}` |
| SSG닷컴 | <https://www.ssg.com/event/eventMain.ssg?tab=experience> | `https://event.ssg.com/eventDetail.ssg?nevntId={id}&domainSiteNo=6005` |
| 롯데ON | <https://www.lotteon.com/p/event/experiencegroup/eventList> | `https://www.lotteon.com/p/event/experiencegroup/eventDtl?evNo={evNo}&mall_no=1` |

썸네일은 500×500 JPEG로 저장한다.

- 11번가: `https://cdn.011st.com/11dims/resize/1000x1000/quality/75/11src/product/{상품번호}/B.webp`
  — 이 CDN은 해외 IP를 451로 막으므로 **한국 브라우저에서 받아**(이미지 URL 직접 열고 캡처 → 정사각 크롭) 저장한다.
- SSG닷컴·롯데ON: 이벤트 상세의 대표 이미지에서 잘라 쓰거나 롯데ON은
  `https://contents.lotteon.com/itemimage/…/dims/resize/500x500` 를 그대로 받는다.

### 쿠팡 카드 형식

```html
<div class="list" id="cpList">
  <a class="item" data-deal="hot trend" data-group="it" href="https://link.coupang.com/a/…" target="_blank" rel="noopener sponsored">
    <img class="thumb" src="assets/img/cp2-{키}.jpg" alt="{상품명}" loading="lazy" width="84" height="84">
    <div class="body">
      <h3 class="title">{상품명}</h3>
      <div class="badges"><span class="badge cat">{제품군}</span><span class="badge rocket">로켓배송</span><span class="badge trend">트렌드</span></div>
      <div class="price-row"><span class="discount">{n}%</span><span class="price">{가격}원</span><span class="was">{정가}원</span></div>
      <span class="go">쿠팡에서 보기</span>
    </div>
  </a>
</div>
```

- 구성: **50건 이상** 유지, 그중 `IT·가전` 10건 이상
  - `data-deal`: 할인율 50% 이상이면 `hot`, 계절·검색량 높은 상품이면 `trend` (둘 다 가능)
  - `data-group`: `it` · `food` · `life` · `beauty` · `baby` 중 하나
  - 정렬은 항상 **할인율 내림차순**
- 배지: `cat`(제품군) + `rocket`(로켓배송, 로켓프레시는 `로켓프레시` 문구) + `trend`(해당 시)
- 링크는 **쿠팡 파트너스에서 생성한 단축 링크**만 넣는다.
  `partners.coupang.com` → 링크 생성 → 상품 링크 → 상품 검색 → 카드에서 `링크 생성` → `link.coupang.com/a/…` 복사
  (파트너스 ID `AF9593969`. 파트너스 상품 검색에 뜨는 상품만 링크가 만들어진다 — 링크 제한 상품은 제외)
- 쿠팡 이미지: 링크 생성 화면이 알려 주는 `product[image]` 경로를
  `https://thumbnail.coupangcdn.com/thumbnails/remote/492x492ex/image/{경로}` 로 받아 500×500 JPEG로 저장.
- 대가성 문구(`.disclosure`)는 절대 지우지 않는다.

## 커밋

- 작성자는 반드시 `conceptten10 <conceptten10@users.noreply.github.com>` (개인 아이디·이메일 노출 방지)
- 푸시 후 `https://conceptten10.github.io/` 200 OK와 이미지·링크를 모바일 390px에서 확인한다.

## 참고

- 모든 카드 링크는 실제 페이지에서 확인한 유효 링크만 넣는다.
- 가격·신청 인원은 확인 시점 기준이라 바뀔 수 있으므로 `.sec-note` 에 기준일을 적는다.

## 정적 섹션 (카드 블록 밖 · 정기 갱신 대상 아님)

2026-12-16에 추가한 고도화 요소. 마커(`TRIALS_*`·`EVENTS_*`·`DEALS_*`) **밖**에 있어서 카드 블록을 통째로 교체해도 사라지지 않는다.

| 요소 | 위치 | 내용 |
| --- | --- | --- |
| 집계 바 `.statbar` | `<header>` 아래 | 체험단·경품·쿠팡 건수, 오늘 마감(D-DAY) 건수, 경쟁률 최저·평균, 기준 시각, 자정까지 카운트다운 |
| '이렇게 골라요' `#how` | `#coupang` 다음 | 선정 기준 3가지 + 운영자 `@concept_ten10` |
| FAQ `#faq` | `#how` 다음 | 접이식(`<details>`) 5개 |
| 공유·맨 위로 `.sharebar` | 푸터 | `navigator.share` → 없으면 링크 복사 / `scrollTo(top)` |

- 집계 바 숫자와 쿠팡 카드의 `▼ N원 아껴요`(`.saved`)는 **페이지의 스크립트가 카드 목록에서 다시 계산**한다.
  (`.item` 개수 · `.badge.dday` 가 `D-DAY`인 카드 수 · 카드 문구의 `N:1` · `.was` − `.price`)
  그래서 카드 블록만 갱신해도 숫자는 저절로 맞는다. 기준 시각은 `#trials .sec-note` 의 `YYYY-MM-DD HH:MM` 을 읽는다.
- 따라서 `TRIALS_START` … `TRIALS_END` 안의 카드 문구에 `신청 29명 · 약 10:1`처럼 **경쟁률을 `N:1` 형태로 남겨야** 집계가 맞는다.
- 스크립트는 추가 `<script>` 블록 하나(클릭 추적 스크립트 바로 앞)이며, GA4·Clarity 스니펫과 클릭 추적 스크립트는 손대지 않는다.
- 카운트다운은 접속 기기의 시계를 기준으로 **KST 자정**까지 남은 시간을 표시한다.
