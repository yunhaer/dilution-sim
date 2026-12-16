# ⚖️ CB·유상증자·워런트 희석 시뮬레이터 (웹도구 2호)

**배포 주소: <https://yunhaer.github.io/dilution-sim/>** (GitHub Pages, `main` 브랜치 루트 · 2026-12-16 배포 완료)

전환사채(CB)·신주인수권부사채(BW)·워런트·유상증자 공시가 뜨면 **① 기존 주주 지분 희석률 ② 오버행(매도 대기 물량) ③ 희석 후 이론 주가 ④ 내 평단가 기준 본전까지 필요한 상승률**을 슬라이더로 즉시 계산하는 **순수 정적 웹사이트**입니다.
서버·빌드·데이터베이스·외부 라이브러리가 전혀 없어서 파일을 그대로 올리면 바로 동작합니다.

```
web-tools/dilution-sim/
├── index.html      ← 시뮬레이터 본체 (HTML + CSS + JS + SVG 차트, 한 파일, 외부 라이브러리 0개)
├── privacy.html    ← 개인정보처리방침 (애드센스 승인에 필요)
├── og-image.png    ← SNS 공유 썸네일 (1200×630)
├── robots.txt      ← 크롤링 허용 + sitemap 위치
├── sitemap.xml     ← 색인용 사이트맵
└── README.md       ← 이 문서
```

## 1. 무엇을 계산하나

| 출력 | 공식 |
|---|---|
| 희석 신주 | `전환·행사 비율 × (발행금액 ÷ 전환가)` — 발행금액 입력 모드. 전환가에 리픽싱 조정률을 곱한 값 사용 |
| 희석률(기존 주주) | `신주 ÷ (기존 발행주식수 + 신주) × 100` |
| 발행주식수 증가 | `기존 + 신주`, 증가율 `신주 ÷ 기존 × 100` |
| 내 지분율 | `내 보유 수량 ÷ 발행주식수 × 100` (희석 전/후 비교) |
| 희석 후 이론가 | `기존 시가총액 ÷ 희석 후 주식수` (시가총액 불변 가정) |
| 자금 유입 반영가 | `(기존 시가총액 + 유상증자 납입금 + 워런트 행사대금) ÷ 희석 후 주식수` |
| 오버행 비중 | `CB·BW·워런트 반영 신주 ÷ 희석 후 주식수 × 100` (유상증자 신주는 이미 유통 물량이라 제외) |
| 본전까지 필요 상승률 | `(내 평단가 ÷ 희석 후 이론가 − 1) × 100` |

- **이벤트는 여러 개 겹칠 수 있습니다**(유증 + CB + 워런트). 이벤트별 희석 기여도와 자금 유입을 표로 분리 표시합니다.
- **리픽싱 슬라이더 70~100%**: 전환가를 70%(통상 하한)까지 낮춰보면 같은 발행금액으로 더 많은 주식이 전환되어 희석이 커지는 것을 볼 수 있습니다.
- **전환·행사 비율 슬라이더 0~100%**: 전액 전환되지 않은 상태(0%)부터 전량 전환(100%)까지 실시간 반영.
- **CB 발행대금은 자금 유입에서 제외**했습니다(발행 시점에 이미 유입된 것으로 보는 보수적 처리). 유상증자 납입금과 워런트 행사대금만 “자금 유입 반영가”에 더합니다.
- **통화 전환**: 원/달러를 바꾸면 주가·평단가·발행금액을 참고 환율(1,380원/$)로 환산해 시나리오를 유지합니다. 실제 적용 환율은 사용자가 다시 입력하면 됩니다.

## 2. 프리셋 3종

| 버튼 | 시나리오 | 결과(기본값) |
|---|---|---|
| 코스닥 영구CB 30% 희석 | 발행주식수 2,000만 주, 주가 3,500원, CB 300억 @3,500원 | 희석률 30.00%, 이론가 2,450원, 오버행 30.0% |
| 나스닥 오퍼링 + 워런트 | 5,000만 주, $2.50, 오퍼링 $20M @$2.00 + 워런트 1,000만 주 @$2.50 | 희석률 28.57%, 이론가 $1.79, 자금 유입 반영가 $2.43 |
| 3자배정 유증 + 리픽싱 | 1,200만 주, 2,800원, 유증 50억 @2,000원 + CB 100억 @3,000원(조정률 70%) | 희석률 37.70%, 이론가 1,744원, 오버행 24.7% |

## 3. 로컬에서 확인하기

```bash
cd web-tools/dilution-sim
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/index.html
```

`index.html`을 더블클릭해도 동작합니다(외부 요청 없음).

## 4. 배포하기 (GitHub Pages — 웹도구 1호와 같은 방식)

1. `yunhaer` 계정에 `dilution-sim` 저장소를 만들고 이 폴더의 파일을 `main` 루트에 올립니다.
   ```bash
   git clone https://github.com/yunhaer/dilution-sim.git
   cp web-tools/dilution-sim/{index.html,privacy.html,og-image.png,robots.txt,sitemap.xml,README.md} dilution-sim/
   cd dilution-sim && git add . && git commit -m "feat: 희석 시뮬레이터" && git push origin main
   ```
2. 저장소 **Settings → Pages** → Source: `Deploy from a branch` / `main` / `/ (root)` → Save
   (또는 `gh api -X POST repos/yunhaer/dilution-sim/pages -f source[branch]=main -f source[path]=/`)
3. 1~2분 뒤 <https://yunhaer.github.io/dilution-sim/> 접속 확인.

- `canonical`·`og:url`·`og:image`·`sitemap.xml`·`robots.txt`는 이미 `https://yunhaer.github.io/dilution-sim/` 기준으로 맞춰져 있습니다. **저장소 이름을 다르게 만들면 이 5곳의 주소를 함께 바꿔 주세요.**
- 다른 도메인을 연결하면 `index.html`의 `canonical`/`og:url`/`og:image`, `privacy.html`의 `canonical`, `robots.txt`의 `Sitemap`, `sitemap.xml`의 `loc`를 교체합니다.

## 5. 배포 후 체크리스트

| 순서 | 할 일 | 이유 |
|---|---|---|
| 1 | Google Search Console + 네이버 서치어드바이저 등록, `sitemap.xml` 제출 | 검색 유입 시작점 |
| 2 | 애드센스 신청 → 승인 후 광고 3곳에 코드 삽입 | 수익화 |
| 3 | (선택) Cloudflare Web Analytics 또는 GA4 삽입 | 유입·체류 확인 |
| 4 | 1호(`stock-calc`) 하단에 2호 링크, 2호 상단/하단에 1호 링크 추가 | 사이트 간 내부 링크는 색인·체류시간에 유리 |

### 애드센스 넣는 위치
`index.html`에서 `class="ad-slot"`을 찾으면 3곳입니다. ① 히어로 아래 ② 이벤트별 상세 표 아래(인라인 250px) ③ FAQ 아래.

```html
<!-- 기존 자리 표시를 아래로 교체 -->
<div class="ad-slot" style="min-height:auto;border:0;background:transparent;">
  <ins class="adsbygoogle"
       style="display:block"
       data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
       data-ad-slot="1234567890"
       data-ad-format="auto"
       data-full-width-responsive="true"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
</div>
```

**승인 전에는 광고 코드를 넣지 마세요.** 승인 심사에서는 `privacy.html`(개인정보처리방침)과 충분한 본문이 있는지 확인하므로 두 페이지를 함께 올려 주세요.

## 6. 검증 결과

두 개의 검증 스크립트로 확인합니다.

```bash
# 1) 동작 검증 — 실제 index.html을 파싱해 미니 DOM을 만들고 페이지 스크립트를 그대로 실행 (Node.js 18+)
node web-tools/dilution-sim-tests/run_tests.js
node web-tools/dilution-sim-tests/run_tests.js --dump   # 초기 화면의 계산 결과를 텍스트로 출력

# 2) 정적 검증 — 마크업/SEO/외부 의존성/스크립트-id 연결
python3 web-tools/dilution-sim-tests/check_static.py
```

`run_tests.js`는 외부 패키지 없이 Node 내장 모듈(fs·vm)만 사용하고, 브라우저 없이도 페이지 스크립트를 실제로 실행해 검증합니다.

- **동작 검증 126개 항목 통과**: 기본 프리셋 계산값(희석률·주식수·이론가·오버행·지분율·본전가), 전환 비율 슬라이더 0/50/100%, 리픽싱 슬라이더 70%, 이벤트 추가/삭제/종류 변경/입력 방식 전환, 프리셋 3종 전환, 자금 유입 반영 토글, 통화 전환(환산·복귀), 결과 복사 텍스트, 결과 이미지 저장, 초기화, 빈 입력·잘못된 입력 방어, 무작위 40개 시나리오(통화·이벤트 0~3개·슬라이더 난수)에서 NaN/undefined·예외 부재.
- **정적 검증 41개 항목 통과**: 태그 짝, id 중복, 외부 리소스 0개, 스크립트가 참조하는 id 존재, JSON-LD(WebApplication+FAQPage 6문항) 파싱·보이는 FAQ 일치, title/description 길이, canonical/OG/twitter, 면책 문구, 애드센스 자리 3곳, 동적 클래스 CSS 정의, 반응형·다크모드 미디어쿼리.
- 계산은 별도 Python 구현으로 기대값을 독립 산출해 대조했습니다(예: 300억 CB @3,500원 → 신주 8,571,428주, 희석률 30.00%, 이론가 2,450원).

## 7. 주의

- 이 사이트는 투자 권유가 아니며, 발행 조건(전환가액 조정 범위, 전환 청구 기간, 락업, 오버행 물량의 실제 매도 시점)은 공시·계약마다 다릅니다. 모든 페이지 하단 면책 문구를 유지해 주세요.
- 계산 가정을 바꾸려면 `index.html`의 `computeModel` 함수만 고치면 됩니다(CORE:START ~ CORE:END 구간). 통화 환산 기준 환율은 같은 파일의 `FX_KRW_PER_USD`입니다.
