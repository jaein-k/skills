# Design Skill — 웹 프레젠테이션 제작

> **기반**: Anthropic 공식 `frontend-design` 스킬 원칙 적용
> Reveal.js를 사용해 독창적이고 production-grade 웹 프레젠테이션을 제작한다.

---

## 핵심 디자인 철학 (공식 frontend-design 원칙)

코드 작성 전, **명확한 미적 방향**을 먼저 수립한다.

> "Bold maximalism and refined minimalism both work — the key is **intentionality**."
> 과도한 사용으로 진부해진 폰트, 클리셰 색상, 예측 가능한 레이아웃은 금지.
> 각 프레젠테이션은 해당 주제와 청중에 맞게 진정성 있게 디자인되어야 한다.

**피해야 할 것들:**
- Arial, Inter, Helvetica, 시스템 기본 폰트
- 보라색 그라디언트 클리셰
- 기본 파란색 기업 디자인
- 텍스트만 있는 슬라이드
- AI가 만든 것 같은 generic 미학

---

## 디자인 워크플로우

### 1. 콘텐츠 분석

슬라이드 명세(content-agent 결과)를 검토한다:
- 슬라이드 수 및 유형 확인
- 주제의 자연스러운 미학 파악 (tech → 다크, 헬스케어 → 클린, 크리에이티브 → 웜)
- 데이터 중심 vs 이야기 중심 구분

### 2. 미적 방향 선택

하나를 선택하고 **완전히 커밋**한다:

| 방향 | 폰트 | 컬러 | 모션 | 적합한 주제 |
|------|------|------|------|-----------|
| **Dark Techy** | 모노스페이스 + 슬랩세리프 | 다크 + 네온 액센트 | 빠른 reveal, 글리치 | AI, 테크, 사이버보안 |
| **Bold Editorial** | 디스플레이 + 세리프 | 고대비 흑백 + 액센트 1개 | 와이프, 초대형 타이포 | 미디어, 패션, 브랜드 |
| **Refined Minimal** | 지오메트릭 산세리프 | 오프화이트 + 뮤트 액센트 | 섬세한 페이드 | 컨설팅, 금융, 럭셔리 |
| **Warm Creative** | 핸드라이팅 + 휴머니스트 | 워밍 페이퍼 + 어시 액센트 | 오가닉 | 교육, 문화, 라이프스타일 |
| **Corporate Sharp** | 클린 산세리프 | 네이비/슬레이트 + 골드/틸 | 선명하고 빠름 | 기업 발표, IR, 투자 |

### 3. 폰트 선택 (Google Fonts)

**절대로 Arial, Inter, Helvetica, 시스템 폰트 사용 금지**

추천 페어링:
- 디스플레이: `Syne`, `Playfair Display`, `Bebas Neue`, `Space Grotesk`, `DM Serif Display`
- 본문: `DM Sans`, `Outfit`, `Lato`, `Source Sans 3`

### 4. 컬러 시스템 정의

CSS 변수로 관리. 하나의 지배색 (60-70%), 보조 1-2개, 액센트 1개.

```css
:root {
  --bg:      #0f0f13;  /* 지배색: 배경 */
  --surface: #1a1a24;  /* 보조: 카드/패널 */
  --text:    #e8e8f0;  /* 텍스트 */
  --muted:   #6b6b80;  /* 보조 텍스트 */
  --accent:  #7c3aed;  /* 액센트 — 오직 하나 */
}
```

### 5. Reveal.js HTML 생성

단일 `index.html` 파일로 생성한다:

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title><!-- 프레젠테이션 제목 --></title>
  <!-- Google Fonts: 선택한 폰트 로드 -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=DM+Sans:wght@300;400&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5/dist/reveal.css" />
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5/dist/theme/black.css" />
  <style>
    /* === COLOR SYSTEM === */
    :root {
      --bg: #0f0f13;
      --surface: #1a1a24;
      --text: #e8e8f0;
      --muted: #6b6b80;
      --accent: #7c3aed;
    }

    /* === TYPOGRAPHY === */
    .reveal { font-family: 'DM Sans', sans-serif; background: var(--bg); }
    .reveal h1 { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 2.8em; line-height: 1.05; letter-spacing: -0.02em; }
    .reveal h2 { font-family: 'Syne', sans-serif; font-size: 1.6em; color: var(--accent); text-transform: uppercase; letter-spacing: 0.05em; }
    .reveal p, .reveal li { color: var(--text); line-height: 1.7; font-weight: 300; }

    /* === COMPONENTS === */
    .accent-line { width: 60px; height: 4px; background: var(--accent); margin: 0.8em 0; }
    .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 2em; text-align: left; }
    .three-col { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 1.5em; text-align: left; }
    .card { background: var(--surface); border-radius: 12px; padding: 1.5em; border-left: 3px solid var(--accent); }
    .big-stat { font-family: 'Syne', sans-serif; font-size: 4.5em; font-weight: 800; color: var(--accent); line-height: 1; }
    .stat-label { color: var(--muted); font-size: 0.9em; margin-top: 0.3em; }
    blockquote { border-left: 4px solid var(--accent); padding: 0.5em 1em; font-style: italic; color: var(--muted); font-size: 1.3em; }
    .source { color: var(--muted); font-size: 0.75em; margin-top: 0.5em; }
    .reveal .progress { color: var(--accent); }
    .reveal .slide-number { color: var(--muted); font-size: 0.75em; }

    /* === SLIDE TYPES === */

    /* 타이틀 슬라이드 */
    .slide-title h1 { font-size: 3.2em; }
    .slide-title .accent-line { width: 80px; height: 5px; }

    /* 섹션 구분 슬라이드 */
    .section-divider .section-num {
      font-family: 'Syne', sans-serif; font-size: 6em; font-weight: 800;
      color: var(--accent); opacity: 0.3; position: absolute; top: 0.2em; right: 0.3em;
    }

    /* 인용 슬라이드 */
    .quote-slide blockquote { font-size: 1.6em; max-width: 85%; margin: 0 auto; }
  </style>
</head>
<body>
<div class="reveal">
  <div class="slides">

    <!-- =================== SLIDE 1: TITLE =================== -->
    <section class="slide-title" data-background-color="var(--bg)">
      <div class="accent-line"></div>
      <h1><!-- 메인 타이틀 --></h1>
      <p style="color: var(--muted); margin-top: 1em;"><!-- 부제 · 날짜 · 발표자 --></p>
    </section>

    <!-- =================== SLIDE 2: HOOK (BIG STAT) =================== -->
    <section data-background-color="var(--bg)">
      <p style="color: var(--accent); font-size: 0.9em; text-transform: uppercase; letter-spacing: 0.1em;"><!-- 컨텍스트 레이블 --></p>
      <div class="big-stat"><!-- 핵심 수치 --></div>
      <div class="stat-label"><!-- 수치 설명 --></div>
      <p style="color: var(--muted); font-size: 0.85em; margin-top: 1.5em;"><!-- 출처 --></p>
    </section>

    <!-- =================== SLIDE 3: TWO COLUMN =================== -->
    <section data-background-color="var(--bg)">
      <h2><!-- 섹션 제목 --></h2>
      <div class="two-col" style="margin-top: 1em;">
        <div class="card">
          <h3 style="color: var(--accent); font-size: 1em; margin-bottom: 0.5em;"><!-- 항목 1 --></h3>
          <p style="font-size: 0.9em;"><!-- 내용 --></p>
        </div>
        <div class="card">
          <h3 style="color: var(--accent); font-size: 1em; margin-bottom: 0.5em;"><!-- 항목 2 --></h3>
          <p style="font-size: 0.9em;"><!-- 내용 --></p>
        </div>
      </div>
    </section>

    <!-- =================== SLIDE 4: THREE GRID =================== -->
    <section data-background-color="var(--bg)">
      <h2><!-- 섹션 제목 --></h2>
      <div class="three-col" style="margin-top: 1em;">
        <div class="card">
          <div style="font-size: 2em; margin-bottom: 0.3em;"><!-- 이모지/아이콘 --></div>
          <h3 style="font-size: 1em; color: var(--accent);"><!-- 항목 --></h3>
          <p style="font-size: 0.85em;"><!-- 설명 --></p>
        </div>
        <div class="card">...</div>
        <div class="card">...</div>
      </div>
    </section>

    <!-- =================== SLIDE 5: QUOTE =================== -->
    <section class="quote-slide" data-background-color="var(--surface)">
      <blockquote><!-- 인용문 --></blockquote>
      <p class="source">— <!-- 이름, 직책, 소속, 연도 --></p>
    </section>

    <!-- =================== SLIDE 6: SECTION DIVIDER =================== -->
    <section data-background-color="var(--accent)">
      <div class="accent-line" style="background: rgba(255,255,255,0.5);"></div>
      <h1 style="color: white; font-size: 2.5em;"><!-- 섹션 제목 --></h1>
      <p style="color: rgba(255,255,255,0.7);"><!-- 섹션 설명 --></p>
    </section>

    <!-- =================== SLIDE 7: CLOSING =================== -->
    <section class="slide-title" data-background-color="var(--bg)">
      <div class="accent-line"></div>
      <h1><!-- 클로징 메시지 --></h1>
      <p style="color: var(--muted); margin-top: 1em;"><!-- 연락처/CTA --></p>
    </section>

  </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/reveal.js@5/dist/reveal.js"></script>
<script src="https://cdn.jsdelivr.net/npm/reveal.js@5/plugin/notes/notes.js"></script>
<script src="https://cdn.jsdelivr.net/npm/reveal.js@5/plugin/highlight/highlight.js"></script>
<script>
  Reveal.initialize({
    hash: true,
    slideNumber: 'c/t',
    transition: 'fade',
    transitionSpeed: 'fast',
    backgroundTransition: 'fade',
    plugins: [RevealNotes, RevealHighlight]
  });
</script>
</body>
</html>
```

### 6. 콘텐츠 채우기

슬라이드 명세의 모든 내용을 HTML에 반영한다:
- `<!-- ... -->` 주석을 실제 콘텐츠로 교체
- 데이터 슬라이드에는 적절한 비주얼 요소 추가
- `.fragment` 클래스로 단계적 공개 효과 추가

### 7. QA 체크리스트

- [ ] 폰트 로딩 확인 (Google Fonts URL 정확한지)
- [ ] 모든 슬라이드에 비주얼 계층 구조 있음
- [ ] 색상 대비 충분 (텍스트 가독성)
- [ ] 플레이스홀더 텍스트 없음
- [ ] 슬라이드 수 적절 (7-15장)
- [ ] 타이틀/클로징 슬라이드가 시각적으로 구분됨
- [ ] 스피커 노트 추가됨

### 8. 미리보기 서버 실행

```bash
python -m http.server 8080 --directory [출력 디렉토리]
# 브라우저에서 http://localhost:8080 열기
```

**키보드 단축키**

| 키 | 기능 |
|----|------|
| `→` / `Space` | 다음 슬라이드 |
| `←` | 이전 슬라이드 |
| `F` | 전체화면 |
| `S` | 발표자 노트 |
| `Esc` | 슬라이드 개요 |

---

## Wrap-up

1. **출력 파일**: `index.html` 경로
2. **선택한 디자인 방향** 및 이유
3. **슬라이드 구조**: 총 N장, 레이아웃 종류
4. **QA 결과**: ✅/‼️
5. **미리보기**: `python -m http.server 8080 --directory [경로]`
