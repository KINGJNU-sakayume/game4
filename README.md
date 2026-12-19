# 탱고 레테 (TANGO LETHE)

> 항구 도시 사르가, 레테 강 하구의 솔레아 지구. 7번 크레인 끝에 한 남자가 나흘째 매달려 있다.
> 당신은 무도장 7호실 바닥에서 깨어난다. 속옷 차림으로, 구두 한 짝만 신고, 이름도 기억하지 못한 채.
> 당신은 형사다. 아마도.

**탱고 레테**는 《디스코 엘리시움》의 구조 — 24개 기술이 내면의 목소리가 되어 말을 거는 대화, 흰색/빨간색 판정, 사고 캐비닛, 체력과 사기, 흐르는 시간과 정치 성향 — 에 대한 오마주로 만든 **한국어 텍스트 수사 RPG**입니다. 세계, 인물, 사건, 문장은 모두 이 게임을 위해 새로 쓴 것입니다.

- 브라우저 하나로 실행 (설치 없음, 서버 없음) — 웹 주소 또는 그림까지 들어 있는 단일 HTML 파일
- 장면 그림 34장(낮·밤·썰물·시신 변형)과 인물 초상 32장, 살아 움직이는 빛과 비, 필름 그레인
- 실시간으로 합성하는 소리: 장소마다 다른 배경음, 오르골 선율, 주사위·판정·알림 효과음
- 스크립트 약 **45만 자** (대사·서술·선택지 본문 약 30만 자), 노드 640여 개, 선택지 1,180여 개
- 장소 15곳, 등장인물 40여 명, 내면의 목소리 24 + 2
- 판정 160여 개(흰색/빨간색), 패시브 판정 100여 개, 사고 25개, 과제 25개
- 사흘 밤과 나흘째 새벽, 여섯 가지 결말(+ 죽음), 인물별 에필로그

## 시작 안내 · Quick start

첫 대화에서는 내면의 목소리가 제시하는 단서를 따라가 보세요. 대사와 판정이 어떻게 이어지는지 보려면 콘텐츠부터 살펴보세요.

Investigate a port city through dialogue and skill checks. Follow the detective’s inner voices for clues, or browse the story content to trace a scene.

- 관련 파일 · Explore — [`content`](content)
- 빌드 · Build — `npm run build`

## 플레이하기

**웹에서:** https://kingjnu-sakayume.github.io/game4/ (GitHub Pages)

**내 컴퓨터에서:** `dist/tango-lethe.html`을 브라우저로 열면 됩니다. 그림이 모두 파일 안에 들어 있습니다. 인터넷 연결이 없으면 글꼴만 기본 글꼴로 대체됩니다.

1. 타이틀에서 아무 키나 누르면 소리가 켜지고 메뉴가 나타납니다.
2. **새 게임** → 원형(사색가 / 감응자 / 완력가 / 탱고꾼)을 고르거나 속성과 대표 기술을 직접 정합니다.
3. **깨어난다.**

### 조작

| 키 | 동작 |
|---|---|
| `1`–`9`, `0` | 선택지 고르기 |
| `↑` `↓` | 선택지 이동 |
| `Space` / `Enter` | 계속 (글이 나오는 중이면 건너뛰기) |
| `C` | 인물 (속성·기술, 기술 포인트 분배) |
| `T` | 사고 캐비닛 |
| `I` | 소지품 (착용·사용) |
| `J` | 일지 (과제·사건 기록) |
| `Esc` | 메뉴 (저장·불러오기·설정) |

마우스나 터치로도 모든 것을 할 수 있습니다. 게임은 장면이 바뀔 때와 날이 바뀔 때 자동 저장되고, 저장 칸 다섯 개와 파일 내보내기/가져오기를 지원합니다. 설정에서 글자 크기, 글 나타나는 속도, 주사위 연출, 화면 효과, 음량(전체·음악·배경음·효과음)을 바꿀 수 있습니다.

## 시스템

- **기술 24개, 속성 4개.** 지성(논리·백과사전·수사학·연극·개념화·시각 계측), 정신(의지·내해·공감·권위·동료애·암시), 육체(인내·고통 역치·신체 기관·전기화학·소름·어스름), 운동(손눈 협응·지각·반응 속도·맵시·손재주·평정). 기술들은 도구가 아니라 인물입니다. 끼어들고, 다투고, 거짓말을 합니다.
- **패시브 판정** — 기술이 충분히 높으면 목소리가 스스로 끼어들어 단서를 줍니다.
- **액티브 판정** — 주사위 2d6 + 기술 + 보정. 흰색 판정은 기술이 오르면 다시 도전할 수 있고, 빨간색 판정은 단 한 번뿐입니다. 1·1은 무조건 실패, 6·6은 무조건 성공.
- **체력과 사기** — 둘 중 하나가 바닥나면 죽습니다. 생선 튀김, 커피, 담배, 럼, 그리고 잠.
- **사고 캐비닛** — 대화 중에 떠오른 생각을 내면화하면 시간이 지나 기술이 바뀝니다.
- **시간과 조수** — 선택 하나에 2분, 이동에 몇 분. 하루 두 번 썰물이 개펄을 드러내고, 매일 한 시간씩 늦어집니다. 새벽 세 시가 넘으면 쓰러집니다.
- **정치 성향과 형사 유형** — 코뮌주의, 초자유주의, 협약주의(중도), 왕당파. 사과하는 형사, 스타 형사, 종말론 형사, 모범 형사, 부랑 형사, 탱고 형사.

## 저장소 구조

```
content/        이야기 스크립트 (.tl) — 00_intro ~ 24_endings
src/js/core.js      유틸리티, 조건식 컴파일러, 효과 파서
src/js/parser.js    .tl 스크립트 파서
src/js/engine.js    게임 상태, 판정, 시간, 이벤트, 실행기
src/js/data/        기술·화자·아이템·사고·과제·사건 기록·결말 데이터
src/js/art.js       무대: 장면 그림 교차 페이드, 깜박이는 빛, 먼지·비, 그레인
src/js/audio.js     WebAudio 합성 소리 (배경음·음악·효과음)
src/js/ui.js        화면(타이틀·형사 만들기·게임·패널·결말), 주사위 연출, 저장
src/css/style.css   스타일
assets/             렌더된 장면 그림(scenes/)과 초상(portraits/), 광원 위치(art.json)
tools/              빌드, 검증, 무작위 플레이 시뮬레이터, 소리 검사
tools/art/          그림을 그리는 코드 (헤드리스 Chromium에서 캔버스로 렌더), 바깥 그림 넣기·광원 맞추기(import.mjs)
docs/DESIGN.md      세계관·사건의 진상·플래그 규약 (스포일러 주의)
docs/SCRIPTING.md   .tl 스크립트 문법
docs/ART_PROMPTS.md ChatGPT 그림 프롬프트 모음 (네오 누아르 화풍: 스타일 바이블, 레퍼런스 사슬, 장면·초상)
docs/ART_STYLE_TEST.md 화풍 고르기: 타이틀 그림을 화풍 10가지로 그려 비교하는 시험
docs/art-ref/       그림 프롬프트에 첨부하는 기준 그림 (키 아트, 초상 기준, 3:2 구도 기준 layout/)
dist/               빌드 결과 (site/ 웹 배포본, tango-lethe.html 단일 파일)
.github/workflows/  GitHub Pages 배포 워크플로
```

## 개발

Node 18 이상.

```bash
npm run validate   # 스크립트 정적 검사: 노드·화자·아이템·조건식·도달 가능성
npm run simulate   # 무작위 플레이 300판: 예외·막다른 길·결말 도달 확인
npm run build      # content/*.tl → src/js/content.bundle.js, dist/site/, dist/tango-lethe.html
npm test           # validate + simulate
npm run art        # tools/art 로 assets/ 의 그림을 다시 렌더 (playwright 필요)
npm run audio      # 소리 검사: 모든 배경음·효과음을 오프라인 렌더해 클리핑·초저역·직류·잡음 이음매를 잰다 (playwright 필요)
```

`index.html`은 개발용이고(`src/js/content.bundle.js`와 `src/js/art.meta.js`를 불러오므로 먼저 `npm run build`), `dist/site/`는 웹 배포본(index.html + assets/), `dist/tango-lethe.html`은 그림까지 모든 것이 한 파일에 들어간 배포본입니다.

### 그림

장면과 초상은 처음에 코드로 그렸습니다. `tools/art/lib.js`(빛·안개·반사·실루엣 도구), `scenes*.js`(장소 16곳 + 표제 그림), `portraits.js`(옆얼굴 실루엣 초상)를 `tools/art/render.mjs`가 헤드리스 Chromium에서 1920×1080 캔버스로 그려 `assets/`에 WebP로 저장하고, 광원 위치를 `assets/art.json`에 적습니다. 게임은 그 위치를 읽어 네온·등대·불꽃을 실시간으로 깜박이게 합니다.

```bash
node tools/art/render.mjs scene quay --variant '{"night":true}'   # 한 장만 tools/art/out/ 에
ART_FONTS=node_modules/@fontsource npm run art                    # 전부 assets/ 에 (간판 글꼴은 선택)
```

지금은 이 그림들을 ChatGPT로 그린 그림으로 바꾸는 중입니다(타이틀이 첫 장). 화풍은 `docs/ART_STYLE_TEST.md`의 시험으로 고른 네오 누아르 일러스트이고, 프롬프트는 `docs/ART_PROMPTS.md`에 있습니다: 스타일 바이블, 기준 그림(`docs/art-ref/`)과 레퍼런스 사슬, 장면 34장과 초상 32장의 프롬프트, 깜빡이는 광원 자리. 만든 그림은 `tools/art/import.mjs`로 게임 규격(장면 1920×1080, 초상 512×640 WebP)에 맞춰 넣고, 생성기가 조금씩 옮겨 그린 광원을 `snap`으로 새 그림에 맞춘 뒤 미리보기로 확인합니다. 바깥 그림을 넣은 뒤에는 `npm run art`가 그것을 코드 그림으로 덮어쓰니 쓰지 마세요.

```bash
node tools/art/import.mjs scene quay_n ~/Downloads/quay_n.png   # 잘라서 assets/scenes/quay_n.webp 로
node tools/art/import.mjs snap quay_n --write                   # 광원 자리를 새 그림의 불빛에 맞춰 art.json 에
node tools/art/import.mjs preview quay_n                        # 광원 자리·글 칸·휴대폰 범위 표시 → tools/art/out/
```

### GitHub Pages 배포 (GitHub Actions)

`.github/workflows/pages.yml`이 배포를 맡습니다.

- **기본 브랜치에 push** → 스크립트 검증 → 무작위 플레이 시뮬레이션 → 빌드 → `dist/site/`(index.html + 그림)를 GitHub Pages에 배포합니다.
- **다른 브랜치에 push** → 검증과 빌드만 하고 배포하지 않습니다 (검사가 실패하면 여기서 걸러집니다).
- **Actions 탭 → Pages → Run workflow** 로 수동 실행할 수도 있습니다.

처음 한 번은 저장소 설정이 필요합니다: **Settings → Pages → Build and deployment → Source** 를 **GitHub Actions** 로 바꾸세요. 그 뒤로는 push할 때마다 자동으로 배포됩니다. 주소는 `https://<사용자 이름>.github.io/<저장소 이름>/` 입니다.

---

*이 게임은 ZA/UM의 《디스코 엘리시움》에서 영감을 받은 팬 오마주이며, 그 작품의 인물·장소·텍스트를 사용하지 않습니다.*
