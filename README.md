# 한판 미니게임 — 미니게임 3종 통합 포털

세 개의 단일 파일 웹게임을 하나의 정적 사이트로 묶은 패키지입니다.
외부 라이브러리·웹폰트·이미지 의존성이 없어서 **폴더를 그대로 올리면 바로 동작**합니다.

```
portal/
├─ index.html                     포털 메인 (게임 카드 3종, 공략, FAQ)
├─ about.html                     사이트 소개 (애드센스 심사용 콘텐츠)
├─ privacy.html                   개인정보처리방침 (쿠키·광고·기록 저장 안내)
├─ 404.html                       없는 페이지 안내
├─ robots.txt
├─ assets/
│  ├─ style.css                   포털 공용 스타일 (모바일/PC 반응형)
│  ├─ app.js                      연도 표시 + 스크롤 등장 효과
│  └─ favicon.svg                 파비콘 (SVG)
└─ games/
   ├─ candle-battle-1min.html     📈 캔들 배틀 (60초)
   ├─ combo-block-puzzle.html     🧩 콤보 블록 퍼즐 (90초)
   └─ auction-mindgame.html       🔨 경매 눈치싸움 (약 2분)
```

---

## 1. 배포 (GitHub Pages 기준)

1. 이 `portal` 폴더의 **내용물**을 저장소 루트(or `docs/`)에 올립니다.
2. GitHub → Settings → Pages → Branch 를 `main` / `/root`(또는 `/docs`)로 지정합니다.
3. `https://<아이디>.github.io/<저장소>/` 로 접속해 메인 → 게임 → 홈 복귀 동선을 확인합니다.
4. 커스텀 도메인을 붙이면 `index.html` 상단의 canonical·og:url 주석을 풀고 주소를 채웁니다.

> 다른 정적 호스팅(Netlify, Vercel, Cloudflare Pages, 카페24 등)도 폴더 업로드만으로 동일하게 동작합니다.
> 서버 사이드 코드(PHP·Node)가 필요 없습니다.

### 배포 전에 바꿀 것 (3곳)

| 위치 | 내용 |
|---|---|
| `about.html`, `privacy.html` | `contact@example.com` → 실제 문의 이메일 (각 파일의 `TODO(배포 전)` 주석 위치) |
| `index.html` head | canonical·og:url 주석 해제 후 실제 주소 입력 |
| 광고 슬롯 | 승인 후 아래 2번 항목의 코드로 교체 |

---

## 2. 광고 코드 넣는 곳 (애드센스 / 애드핏)

슬롯은 모두 **점선 박스 placeholder**로 미리 자리를 잡아 두었습니다.
승인 후 점선 박스(`data-ad-slot` 속성이 붙은 요소)를 아래 코드로 바꾸면 됩니다.

### 슬롯 위치

| 슬롯 ID | 파일 | 위치 |
|---|---|---|
| `home-below-games` | `index.html` | 게임 카드 3개 아래 |
| `home-above-footer` | `index.html` | 푸터 위 CTA 배너 아래 |
| `game-candle-lobby` | `games/candle-battle-1min.html` | 로비 하단(개장하기 버튼 아래) |
| `game-combo-start` | `games/combo-block-puzzle.html` | 시작 화면 카드 하단 |
| `game-auction-lobby` | `games/auction-mindgame.html` | 로비 하단(경매장 입장 버튼 아래) |

게임 플레이 중 화면(캔들 차트, 보드, 입찰 화면)에는 광고를 넣지 않았습니다.
조작을 방해하지 않도록 **로비/시작·결과 화면에만** 배치했고, 원하면 결과 화면에도 같은 방법으로 추가할 수 있습니다.

### (A) 구글 애드센스

`index.html` head 안, `<link rel="stylesheet">` 위에 한 번만 넣습니다.

```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
```

그리고 각 슬롯 자리의 `<div class="ad-slot" data-ad-slot="...">…</div>`를 아래로 교체합니다.

```html
<div class="ad-slot running">
  <ins class="adsbygoogle"
       style="display:block"
       data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
       data-ad-slot="0000000000"
       data-ad-format="auto"
       data-full-width-responsive="true"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
</div>
```

`data-ad-slot` 값은 애드센스 화면에서 광고 단위를 만들 때 발급되는 숫자입니다. 슬롯마다 다릅니다.
`class="ad-slot running"` 으로 바꾸면 점선 테두리가 사라지고 광고만 깔끔하게 표시됩니다.

### (B) 카카오 애드핏

```html
<ins class="kakao_ad_area" style="display:none;"
     data-ad-unit="DAN-XXXXXXXX"
     data-ad-width="320"
     data-ad-height="100"></ins>
<script type="text/javascript" src="//t1.daumcdn.net/kas/static/ba.min.js" async></script>
```

- `ba.min.js` 스크립트는 페이지마다 한 번만 넣으면 됩니다.
- 320×100(모바일 배너) 기준입니다. 300×250을 쓸 경우 `data-ad-width/height`를 함께 바꾸고
  `.ad-slot.running` 에 `min-height:250px` 를 주면 레이아웃이 흔들리지 않습니다.

### 애드센스 승인 팁 (이 패키지에 이미 반영된 것)

- ✅ 소개(about)·개인정보처리방침(privacy) 페이지 존재, 푸터에서 모든 페이지 연결
- ✅ 쿠키·맞춤 광고·제3자 광고(Google, 카카오) 안내 문구
- ✅ 문의처 표기
- ✅ 광고 영역에 `ADVERTISEMENT` 표기 (콘텐츠와 구분)
- ✅ 모바일 대응, 빠른 로딩(외부 리소스 0)
- ✅ 오락용 콘텐츠임을 명시(투자 권유 아님) — 금융 콘텐츠 오인 방지
- ⬜ 배포 후 `ads.txt` 추가 (`google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`)
- ⬜ Search Console·애드센스에 사이트 등록 후 소유 확인

---

## 3. 게임 파일에 추가한 것

원본 게임 3종은 그대로 두고, 포털용 사본에만 아래를 덧붙였습니다.

- 로비·시작 화면과 결과 화면 하단에 **`🏠 미니게임 홈` / `다른 게임` 링크** (`../index.html` 상대 경로)
- 같은 위치에 **광고 슬롯 placeholder**
- 위 요소 전용 CSS(`.mgh-nav`, `.mgh-link`, `.mgh-ad`) — 게임 고유 스타일과 충돌하지 않도록 `mgh-` 접두사 사용

게임 로직·점수·기록 저장 키는 원본과 동일합니다.

---

## 4. 로컬에서 확인하기

```bash
cd portal
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

`file://` 로 열어도 대부분 동작하지만, 상대 경로·파비콘 확인은 HTTP 서버로 여는 편이 정확합니다.
