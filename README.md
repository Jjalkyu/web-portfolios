# 인터랙티브 웹 포트폴리오 5종 — v2

같은 히어로에 색만 바꾼 사이트가 아니라, **레이아웃 문법·조작 패러다임·핵심 기술이 서로 겹치지 않는 다섯 개의 다른 세계**입니다.
크몽 상세페이지·포트폴리오에 올릴 수 있는 **실제로 동작하는 데모**이자 **납품 가능 범위의 표본**입니다.

- 외부 라이브러리 0 · CDN 0 · 웹폰트 0 (HTML + CSS + Vanilla JS + Canvas 2D / Web Audio / DOM)
- 이미지 파일 0 — 화면에 보이는 그림은 전부 CSS 그라디언트·Canvas·SVG로 그립니다
- PC 마우스 / 모바일 터치 조작 분리 (`touch-action:none`, 포인터 이벤트, 핀치 줌)
- 브랜드는 모두 **가상**입니다 (PRISM AUDIO · KRAFTWERK.KR · JJALKYU OS · TERRA ARCHIVE · FRAME 24)

---

## 1. 여는 방법

| 방법 | 설명 |
|---|---|
| 전체 보기 | `web-portfolios/index.html` 더블클릭 (5종 허브) |
| 한 사이트만 | `web-portfolios/0N-*/index.html` — 소스 버전 |
| 단일 파일 | `web-portfolios/portfolio-0N-*.html` = `downloads/portfolio-0N-*.html` — CSS/JS 인라인, 오프라인 1파일 |
| 고객에게 링크로 | GitHub Pages (Jjalkyu/web-portfolios) |

---

## 2. 다섯 개의 세계

| # | 브랜드(가상) | 첫 화면 | 조작 패러다임 | 핵심 기술 |
|---|---|---|---|---|
| 01 | **PRISM AUDIO** | 풀스크린 다크 3D 프리즘 공간 | 공간 회전 + 소리 | Canvas 3D 투영 와이어프레임, **Web Audio 신시사이저**(음계·화음·필터·딜레이), 4개 사운드 챕터 |
| 02 | **KRAFTWERK.KR** | 네오-브루탈리즘 물리 놀이터 | 잡아서 던지기 | 자체 **2D 강체 물리엔진**(OBB SAT 충돌·임펄스·마찰), 중력 반전, 폭발 |
| 03 | **JJALKYU OS** | 데스크톱 OS (메뉴바·아이콘·독) | 창 관리 + 명령 | **윈도우 매니저**(드래그·최소화·최대화·z-index), 실제 명령이 도는 터미널, 3D 뷰어, 그림판 |
| 04 | **TERRA ARCHIVE** | 무한 2D 리서치 보드 | 줌 + 패닝 | 카메라 행렬(40~200%), 휠·핀치 줌, 미니맵, 아이템 포커스 애니메이션 |
| 05 | **FRAME 24** | NLE 영상 편집기 | 플레이헤드 스크럽 | 멀티트랙 타임라인, 24초 재생·컷 전환, LUT 인스펙터, 화면비 2.39:1 / 16:9 / 9:16 |

### 사이트별 상세

**01 PRISM AUDIO — 공간 사운드 · 3D 사운드 아티스트**
- 상단 내비 없음. 화면 전체가 하나의 3D 공간이고, 텍스트는 하단 중앙 오버레이.
- 마우스/터치를 움직이면 프리즘 결정이 굴절·회전하고, 클릭하면 그 x좌표가 음계가 되어 화음이 울립니다.
- 사운드 챕터 4개(REFRACTION · RESONANCE · DISPERSION · ECHO FIELD)가 공간·팔레트·루트음을 바꿉니다.
- Web Audio: 오실레이터 2개 + 로우패스 + 딜레이 피드백. 음소거 토글, 드래그 속도에 따라 필터가 열립니다.

**02 KRAFTWERK.KR — 스트리트 · 전시 매거진**
- 3px 검정 테두리, 크림 + 네온 옐로우 + 코발트, 초대형 고딕, 스티커·배지, 마퀴 티커.
- 카드·스티커 11개가 중력으로 떨어져 쌓이고, 잡아 던지면 회전·충돌·마찰이 계산됩니다.
- `중력 반전` · `폭발` · `다시 쌓기` · `일시정지`, 카드 클릭 → 기사 시트.

**03 JJALKYU OS v2.6 — 인터랙티브 아카이브 OS**
- 상단 메뉴바 + 바탕화면 아이콘 + 하단 독 + 글래스 창. 창은 드래그·최소화·최대화·포커스 전환.
- `Terminal.sh`: `help`, `ls`, `cat about.txt`, `open works|viewer|paint`, `whoami`, `date`, `neofetch`, `clear` 등 실제 동작.
- `3D_Viewer.app`: 정육면체·토러스·피라미드, 법선 조명 셰이딩 / 와이어 토글, 드래그 회전.
- `Paint_Canvas.app`: 색·굵기·지우개로 실제 드로잉, `Works/` 6개 프로젝트 → 상세 창.

**04 TERRA ARCHIVE — 건축 · 공간 리서치 맵**
- 세로 스크롤 없음. 점 그리드 무한 평면 위에 도면(SVG)·모형·스티커 메모·판단 로그가 흩어져 있습니다.
- 휠/핀치/버튼으로 40~200% 줌, 드래그로 사방 패닝, 미니맵 클릭으로 이동, 아이템 클릭 시 부드러운 카메라 포커스.
- `✎` 버튼으로 그 자리에 메모를 추가하고 바로 타이핑할 수 있습니다.

**05 FRAME 24 — 시네마틱 필름 · 모션**
- 미디어 빈 + 와이드 뷰포트 + 컬러 인스펙터 + 멀티트랙 타임라인(V1·V2·A1).
- 플레이헤드를 끌면 00:00~00:24가 스크럽되고 5개 씬이 실시간 컷 전환, 타임코드는 24fps 기준.
- LUT 5종(NONE · TEAL · WARM · BLEACH · NOIR) + 노출/대비/채도 슬라이더, 화면비 2.39:1 / 16:9 / 9:16, 삼분할 가이드.

---

## 3. 검수 결과

`tools/verify_v2.py` — 헤드리스 Chromium, **데스크톱 1440×900 / 모바일 390×844**에서 사이트별 실제 인터랙션 검사.

```
01: 19/19   02: 22/22   03: 24/24   04: 22/22   05: 24/24   →  111/111 checks passed
```

공통 확인 항목

- 콘솔/페이지 에러 **0건**
- 문서 가로 오버플로 **0px**
- `file://` 외 외부 요청 **0건** (CDN·폰트·이미지 없음)
- 금지 브랜드(실제 회사명) **0건**

사이트별 확인 항목(요약)

| 사이트 | 데스크톱 | 모바일 |
|---|---|---|
| 01 | 캔버스 `touch-action:none`, 챕터 전환 문구·팔레트, 드래그 시 캔버스 변화, 사운드 토글 | 터치 드래그 회전, 드래그 후 `scrollY 0` |
| 02 | 바디 11개, 중력 낙하, 드래그 이동, 중력 반전 상태, 폭발 임펄스, 카드 클릭 시트 | 터치 드래그, 시트 열림 |
| 03 | About 기본 열림, 아이콘→터미널, `help`/`ls` 출력, 창 드래그 좌표 변화, Works 6개, 프로젝트 창, 3D 렌더, 그림판 픽셀 | 터미널·Works·3D·그림판 모두 동작 |
| 04 | 휠 줌(53→137%), 줌아웃 버튼, 패닝 좌표 변화, 아이템 포커스 선택, 미니맵 이동, 메모 추가 | 줌·패닝·포커스·메모 |
| 05 | 스크럽 시간코드 변화(00:00:00→00:14:21), 씬 전환, LUT 필터·오버레이, 화면비 전환, 재생 진행, 노출 슬라이더 | 동일 + 9:16 기본 |

```bash
cd web-portfolios
python3 tools/verify_v2.py        # 사이트별로 나눠 실행: python3 tools/verify_v2.py 03
python3 tools/capture_v2.py       # previews_v2 촬영
```

> 이 환경에서 Playwright Chromium 실행 시 `libnspr4.so`가 없어
> `LD_LIBRARY_PATH=/workspace/.local/syslibs/usr/lib/x86_64-linux-gnu` 를 앞에 붙여야 하고,
> `/dev/shm`이 64MB라 `--disable-dev-shm-usage` 플래그가 필요합니다(스크립트에 포함).

---

## 4. 프리뷰

`previews_v2/` — 실제 인터랙션을 수행한 상태로 촬영. 데스크톱 1440×900, 모바일 390×844(2x).

```
01-sonic-prism-01-space.png        -02-dispersion.png   -03-echo-field.png   -01-space-m.png
02-brutal-physics-01-pile.png      -02-explode.png      -03-sheet.png        -01-pile-m.png
03-studio-os-01-desktop.png        -02-terminal.png     -03-works.png  -04-viewer.png  -05-paint.png  -01-desktop-m.png
04-infinite-canvas-01-board.png    -02-zoom.png         -03-focus.png        -01-board-m.png
05-timeline-cinema-01-title.png    -02-grade.png        -03-type.png         -01-title-m.png
```

허브 썸네일용 `*-hero.jpg`(1200×750) 포함. v1 프리뷰는 `previews/`에 그대로 남아 있습니다.

---

## 5. 폴더 구조

```
web-portfolios/
  index.html                 5종 허브 (카드형, 썸네일)
  01-sonic-prism/            index.html · assets/style.css · assets/app.js
  02-brutal-physics/
  03-studio-os/
  04-infinite-canvas/
  05-timeline-cinema/
  portfolio-0N-*.html        단일 파일 빌드 (허브 링크 대상)
  previews_v2/               v2 프리뷰 PNG + hero JPG
  previews/                  v1 프리뷰 (보관)
  _v1/                       v1 사이트 5종 · 단일 파일 (보관)
  research.md                인터랙티브 웹 트렌드 리서치
  tools/
    build_single_v2.py       단일 HTML 빌드 → downloads/ + 루트
    verify_v2.py             기능 검수 111항목
    capture_v2.py            프리뷰 캡처
    verify.py · capture.py · build_single.py · smoke.py   (v1 도구)

downloads/
  portfolio-01-sonic-prism.html
  portfolio-02-brutal-physics.html
  portfolio-03-studio-os.html
  portfolio-04-infinite-canvas.html
  portfolio-05-timeline-cinema.html
```

재빌드:

```bash
cd web-portfolios
python3 tools/build_single_v2.py   # 소스 수정 후 단일 HTML 재생성
python3 tools/verify_v2.py 03      # 해당 사이트 검수
python3 tools/capture_v2.py 03     # 해당 사이트 프리뷰
```

---

## 6. 납품 시 재사용

- **브랜드 교체** — 각 `style.css` 상단 `:root` 변수(색·폰트)와 `app.js`의 데이터 배열만 바꾸면 전체 톤이 바뀝니다.
  - 01 `CHAPTERS`(챕터·루트음·색), 02 `ITEMS`(카드·스티커), 03 `WORKS`, 04 보드 아이템(HTML), 05 `SCENES`.
- **효과만 떼어 쓰기**
  - 3D 와이어프레임 투영 → 01 `draw()`의 회전·원근 계산
  - 웹 오디오 신스 → 01 `ensureAudio()/playNote()`
  - 강체 충돌 → 02 `collide()/resolve()` (SAT + 임펄스)
  - 창 관리 → 03 `spawn()/wire()/toggleMax()`
  - 카메라 줌·패닝 → 04 `zoomAt()/animateTo()`
  - 타임라인 스크럽 → 05 `tFromX()/seek()`
- **주의** — fps를 "보장"한다고 쓰지 마세요. 기기·브라우저에 따라 다릅니다.

---

## 7. 사실 표기

- PRISM AUDIO · KRAFTWERK.KR · JJALKYU OS · TERRA ARCHIVE · FRAME 24 는 **모두 가상 브랜드**입니다.
- 05의 타임코드·LUT·클립은 데모용이며 실제 영상 파일을 재생하지 않습니다(Canvas/DOM 애니메이션).
- 01의 사운드는 Web Audio로 실시간 합성하며, 브라우저 자동재생 정책상 첫 터치/클릭 이후에 울립니다.
- 모든 데모는 메모리 안에서만 동작합니다(저장소·결제·서버 없음).
