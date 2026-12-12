# 출처와 라이선스

데이터는 2026-12-12에 받았다. `npm run data`를 실행하면 같은 원본에서 다시 만든다(`scripts/build-data.mjs`).

| 쓰는 곳 | 출처 | 라이선스 |
|---|---|---|
| 국경, 나라 모양 (`src/data/world-paths.json`) | [Natural Earth](https://www.naturalearthdata.com/) 1:10m Admin 0 Countries, 한국 관점판 `ne_10m_admin_0_countries_kor` (v5.1.x, github.com/nvkelso/natural-earth-vector). 단순화해서 Natural Earth 1 투영으로 바꿈 | 퍼블릭 도메인 |
| 나라 이름 한국어, 대륙, 인구 | 위 Natural Earth 파일의 `NAME_KO`, `REGION_UN` | 퍼블릭 도메인 |
| 수도 한국어 | [Wikidata](https://www.wikidata.org/) 수도(P36)의 한국어 라벨 | CC0 |
| 이름·수도 손질 | `data/overrides.json`. 외교부 국가·지역 정보와 국립국어원 표기를 기준으로 직접 고침 | 사실 정보 |
| 국기 (원본 `data/flags-svg/*.svg`, 게임에 쓰는 그림 `public/flags/*.webp`) | [country-flags](https://github.com/hampusborgos/country-flags) 커밋 `c09927e`(2026-03-10). Wikimedia Commons에서 가져와 각 나라 법령에 맞춰 다듬은 실제 비율 SVG. `npm run flags`가 크롬으로 폭 640 WebP로 그림 | 저장소 설명: "flags are in public domain" |
| 글꼴 (`index.html`에서 불러옴) | [Pretendard](https://github.com/orioncactus/pretendard) 1.3.9, jsDelivr CDN의 dynamic subset | SIL Open Font License 1.1 |
| 캐릭터 그림 (`public/art/`) | Higgsfield `nano_banana_3`(Nano Banana 3)로 이 게임을 위해 생성 | 생성물 |

## 정치적으로 갈리는 부분을 다룬 방식

- 국경은 한국 정부 관점판을 따른다. 크림반도는 우크라이나, 소말릴란드는 소말리아, 북키프로스는 키프로스로 그린다. 서사하라는 문제로 내지 않고 회색으로만 그린다.
- 나라 목록은 유엔 회원국 193개에 바티칸, 팔레스타인, 대만, 코소보를 더한 197개다.
- 이스라엘과 팔레스타인은 수도를 두고 국제적으로 의견이 갈려서 수도 문제에서 뺀다.
