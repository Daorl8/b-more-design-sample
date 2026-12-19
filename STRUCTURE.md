# STRUCTURE · b-more-design-sample (v0.2 · 원페이지 · Gallery House)

```
b-more-design-sample/
├─ index.html                   단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                name = b-more-design-sample → b-more-design-sample.lgt3232.workers.dev
├─ .assetsignore                img/ · _old/ · 문서 · _deploy 배포 제외
├─ bm-gilda-v01.woff2           영문 세리프(Gilda Display · 라틴만)
├─ bm-pretendard-v02.woff2      본문 · 한글(Pretendard 300–700)
├─ bm-hero.webp                 히어로(#72 · 16:9 · 화면 폭)
├─ bm-{living,kitchen,bath,entry,bed}1–3.webp   공간별 큰 사진 1(16:9) + 작은 사진 2(거실 · 주방 · 침실 3:2 / 욕실 · 현관 4:5) · v0.2 사장님 사진
├─ bm-film.webp                 영상 표지(#100 · 16:9)
├─ bm-entry2-v02.webp           현관 쌍 왼쪽(#71 · 워터마크 뺀 크롭 · v0.1.1)
├─ _old/                        옛 Pretendard v01 · v012/(v0.2 전 사진 · index · 배포 제외)
├─ bm-3d.webp                   3D 제안 이미지(v0.2 사장님 PDF 그림 899×505)
├─ og-bm.jpg · favicon.png
├─ img/                         원본 103장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(Be More Design + 영문 한 줄 + 소개 + 버튼 → 화면 폭 사진) → `#philosophy` → `#rooms`(5공간) → `#film`(유튜브) → `#scope`(띠 · 카테고리 6 + 지역 + 소개 문장 + 3D) → `#contact`(전화 + 채널 4 + 정보 3줄 + 지도) → 푸터 + `.quick`(견적 문의 · 전화 · 길찾기 · v0.2).

## 규칙
- 색: 흰 #FFF · 띠 #F4F4F4 · 먹색 #1A1A1A · 보조 #606060 · 선 #E2E2E2(중성 · 따뜻한 색은 사진에만).
- 유튜브: `#yt[data-id]` · IO 40%에서 무음 자동재생 + `.yt-sound`(iframe 앞 · 포커스 이동) · 로드 전 클릭 · Enter는 소리 재생 · 포스터 bm-film(#100) (R-81).
- `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 899.98(R-70) · 시간 nw(R-74) · 「네이버 플레이스」(R-77 · R-79) · 슬래시 단어 nw(R-82) · 모서리 2px.
- 나타나기: 902디자인 방식(화면에 들어온 것만 · 스크롤로 지나친 것 켜기 · 다 켜지면 감시 해제 · 인쇄 땐 전부) · 리빌 안 absolute는 `.yt` 자식(.yt가 relative) · `.promise li::before`.

## 링크
- 견적 문의 = 블로그 견적문의 글 223528553966(v0.2) · 전화 tel:07047920537(Contact 큰 번호 · 푸터) · 네이버 플레이스 1042741566 · 블로그 b_more_design · 인스타 @b_more_design · 유튜브 @비모어디자인 · 오늘의집 experts/myhome/23337266
