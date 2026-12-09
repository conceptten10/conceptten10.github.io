# 알짜 체험단 & 쿠팡 특가 모음 (alzza-hub)

스레드 **[@concept_ten10](https://www.threads.com/@concept_ten10)** 프로필 링크용 정적 랜딩페이지.
GitHub Pages로 배포되며, 매일 오전 10시 정기 작업이 이 저장소의 카드 목록을 갱신한다.

- 배포 주소: <https://conceptten10.github.io/>
- 빌드 과정 없음. `index.html` 하나에 CSS까지 들어 있다. (Jekyll 비활성: `.nojekyll`)

## 구조

```
index.html            페이지 본문 (CSS 인라인)
assets/img/*.jpg      상품 썸네일 500×500
.nojekyll             GitHub Pages의 Jekyll 처리 끄기
```

## 자동 갱신 규칙 (정기 작업용)

`index.html` 안의 두 블록만 통째로 교체한다. 나머지 머리말·푸터·문구는 건드리지 않는다.

| 블록 | 마커 | 내용 |
| --- | --- | --- |
| 무료 체험단 | `<!-- TRIALS_START -->` … `<!-- TRIALS_END -->` | `<div class="list">` 안에 카드 `<a class="item">` 나열 |
| 쿠팡 특가 | `<!-- DEALS_START -->` … `<!-- DEALS_END -->` | `<div class="list">` 안에 카드 `<a class="item">` 나열 |

갱신할 때 함께 고칠 곳:

- 머리말 `.stamp` 의 `최종 업데이트 YYYY-MM-DD`
- 섹션 제목 옆 `.count` 의 건수 (`4건`, `5건`)
- 쿠팡 섹션 `.sec-note` 의 기준일

### 체험단 카드 형식

```html
<a class="item" href="신청 링크" target="_blank" rel="noopener">
  <img class="thumb" src="assets/img/11st-{상품번호}.jpg" alt="{상품명}" loading="lazy" width="84" height="84">
  <div class="body">
    <h3 class="title">{상품명}</h3>
    <div class="badges">
      <span class="badge free">0원 무료</span>
      <span class="badge dday">D-{n}</span>
      <span class="badge count">{n}명 모집</span>
    </div>
    <div class="meta">{특징} · {마감일} 마감 · 발표 {발표일} · {n}명 신청</div>
    <span class="go">체험단 신청</span>
  </div>
</a>
```

- 첫 카드에만 `class="item pick"` 과 `<span class="pick-tag">오늘의 1픽</span>` 를 붙인다.
- 링크는 `https://m.11st.co.kr/trials/products/{상품번호}?epgPrdSeqs={회차}` 형식(회차 필수).
- 썸네일: `https://cdn.011st.com/11dims/resize/400x400/quality/75/11src/product/{상품번호}/B.webp`
  — 이 CDN은 해외 IP를 451로 막으므로 **한국 브라우저에서 받아** 500×500 JPEG로 저장한다.

### 쿠팡 카드 형식

```html
<a class="item" href="https://www.coupang.com/vp/products/{id}?itemId={itemId}&amp;vendorItemId={vendorItemId}" target="_blank" rel="noopener sponsored">
  <img class="thumb" src="assets/img/cp-{키}.jpg" alt="{상품명}" loading="lazy" width="84" height="84">
  <div class="body">
    <h3 class="title">{상품명}</h3>
    <div class="badges"><span class="badge rocket">로켓배송</span><span class="badge count">{분류}</span></div>
    <div class="price-row"><span class="discount">{n}%</span><span class="price">{가격}원</span><span class="was">{정가}원</span></div>
    <span class="go">쿠팡에서 보기</span>
  </div>
</a>
```

- 쿠팡 파트너스 승인 뒤에는 `href` 만 `link.coupang.com` 수익 링크로 바꾸면 된다. 카드 구조는 그대로.
- 카드는 **할인율 내림차순(높은 순)** 으로 정렬한다.
- 대가성 문구(`.disclosure`)는 절대 지우지 않는다.

## 참고

- 쿠팡 이미지: `https://thumbnail.coupangcdn.com/...` 의 `492x492ex` 썸네일을 500×500 JPEG로 저장.
- 모든 카드 링크는 실제 페이지에서 확인한 유효 링크만 넣는다.
