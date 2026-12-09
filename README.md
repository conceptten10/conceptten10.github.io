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

페이지는 두 섹션이다.

| 섹션 | id | 구성 |
| --- | --- | --- |
| 무료 체험단 | `#trials` | 플랫폼 탭(전체/11번가/SSG닷컴/롯데ON) + 플랫폼별 그룹 |
| 쿠팡 | `#coupang` | 탭(전체/고할인 특가/트렌드 인기) + `고할인 특가`·`지금 뜨는 트렌드` 두 그룹 |

## 자동 갱신 규칙 (정기 작업용)

`index.html` 안의 두 블록만 통째로 교체한다. 나머지 머리말·푸터·문구는 건드리지 않는다.

| 블록 | 마커 | 내용 |
| --- | --- | --- |
| 무료 체험단 | `<!-- TRIALS_START -->` … `<!-- TRIALS_END -->` | 플랫폼별 `<div class="group" data-cat="…">` 묶음 |
| 쿠팡 | `<!-- DEALS_START -->` … `<!-- DEALS_END -->` | `data-cat="deal"` · `data-cat="trend"` 두 그룹 |

`data-cat` 값은 탭 버튼의 `data-filter` 값과 같아야 필터가 동작한다.
(`11st` · `ssg` · `lotteon` · `deal` · `trend`, 전체는 `all`)

갱신할 때 함께 고칠 곳:

- 머리말 `.stamp` 의 `최종 업데이트 YYYY-MM-DD`
- 각 섹션 제목 옆 `.count` 건수 (`8건`, `13건`)
- 탭 버튼 안 `<span class="n">` 숫자 (전체 = 그룹별 카드 합계)
- 그룹 머리 `.gmeta` 문구(건수·응모 방식)와 `.sec-note` 기준일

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

### 쿠팡 그룹 형식

```html
<div class="group" data-cat="deal">
  <div class="group-head"><span class="pdot pdeal"></span><span class="gname">고할인 특가</span><span class="gmeta">할인율 높은 순</span></div>
  <div class="list">
    <a class="item" href="https://link.coupang.com/a/…" target="_blank" rel="noopener sponsored">
      <img class="thumb" src="assets/img/cp-{키}.jpg" alt="{상품명}" loading="lazy" width="84" height="84">
      <div class="body">
        <h3 class="title">{상품명}</h3>
        <div class="badges"><span class="badge deal">특가</span><span class="badge rocket">로켓배송</span><span class="badge count">{분류}</span></div>
        <div class="price-row"><span class="discount">{n}%</span><span class="price">{가격}원</span><span class="was">{정가}원</span></div>
        <span class="go">쿠팡에서 보기</span>
      </div>
    </a>
  </div>
</div>
```

- 구성: **고할인 특가 7건 + 트렌드 인기 5~7건 = 12~15건**
  - `deal`: 로켓배송 고할인(가급적 50% 이상)을 **할인율 내림차순**으로
  - `trend`: 그 시기의 검색량·수요가 높은 계절 상품(겨울 가습기·온열·보습·연말 선물·인기 간식/건강식품 등)
    — 배지는 `trend` + 분류 배지, 로켓배송이 확인된 건만 `rocket` 배지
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
