# PPTX Skill — 파워포인트 제작

> **기반**: Anthropic 공식 `pptx` 스킬 원칙 + 워크플로우 적용
> python-pptx / PptxGenJS를 사용해 전문적인 .pptx 파일을 제작한다.

---

## 핵심 도구

| 작업 | 명령어 |
|------|--------|
| 텍스트 추출 | `python -m markitdown presentation.pptx` |
| 썸네일 생성 | `python thumbnail.py presentation.pptx` |
| XML 언팩 | `python unpack.py presentation.pptx unpacked/` |
| 신규 제작 | python-pptx (Python) 또는 PptxGenJS (Node.js) |

> ⚠️ **"첫 번째 렌더링은 거의 항상 틀린다."**
> QA를 확인 단계가 아닌 버그 헌트로 접근하라. 최소 1회 수정-검증 사이클 필수.

---

## 디자인 원칙 (공식 pptx 스킬 기준)

### 컬러 전략
- **60-70%** 지배색 (배경, 넓은 영역)
- **20-30%** 보조색 (카드, 구분선)
- **10%** 선명한 액센트 (CTA, 수치 강조)
- 주제별 추천 팔레트:

| 주제 | 팔레트 |
|------|--------|
| Tech/AI | 다크 네이비 + 일렉트릭 블루/퍼플 |
| 금융 | 딥 슬레이트 + 골드 |
| 헬스케어 | 클린 화이트 + 틸/그린 |
| 크리에이티브 | 오프화이트 + 테라코타/세이지 |

### 타이포그래피
- 타이틀 슬라이드: **40-48pt**, bold, 개성 있는 폰트
- 섹션 헤더: **32-36pt**
- 본문: **14-16pt** (절대 더 작게 쓰지 않음 — 프로젝터 가독성)

### 레이아웃 다양성 (순환 적용)
- **풀블리드 타이틀**: 오프닝, 섹션 구분
- **투컬럼**: 비교, Before/After
- **3열 그리드**: 3가지 요소
- **하프블리드 이미지**: 이미지 40% + 텍스트 60%
- **빅 스탯**: 핵심 수치 강조
- **인용 슬라이드**: 전문가 발언

### 비주얼 규칙
모든 슬라이드에 최소 1개의 시각 요소: 아이콘, 차트, 이미지, 도형, 다이어그램
**텍스트만 있는 슬라이드 금지**

---

## 제작 워크플로우

### 경로 A: python-pptx로 신규 제작

```bash
pip install python-pptx pillow --quiet
```

**기본 템플릿 코드:**

```python
from pptx import Presentation
from pptx.util import Inches, Pt
from pptx.dml.color import RGBColor
from pptx.enum.text import PP_ALIGN

# === 설정 ===
prs = Presentation()
prs.slide_width  = Inches(13.33)  # 16:9 와이드스크린
prs.slide_height = Inches(7.5)

# 컬러 팔레트
BG      = RGBColor(0x0F, 0x0F, 0x13)
SURFACE = RGBColor(0x1A, 0x1A, 0x24)
TEXT    = RGBColor(0xE8, 0xE8, 0xF0)
MUTED   = RGBColor(0x6B, 0x6B, 0x80)
ACCENT  = RGBColor(0x7C, 0x3A, 0xED)

BLANK = prs.slide_layouts[6]  # 빈 레이아웃


def set_bg(slide, color=BG):
    fill = slide.background.fill
    fill.solid()
    fill.fore_color.rgb = color


def add_text(slide, text, l, t, w, h, size=18, bold=False,
             color=TEXT, align=PP_ALIGN.LEFT, wrap=True):
    tx = slide.shapes.add_textbox(Inches(l), Inches(t), Inches(w), Inches(h))
    tf = tx.text_frame
    tf.word_wrap = wrap
    p = tf.paragraphs[0]
    p.alignment = align
    r = p.add_run()
    r.text = text
    r.font.size = Pt(size)
    r.font.bold = bold
    r.font.color.rgb = color
    return tx


def add_rect(slide, l, t, w, h, color=ACCENT, radius=None):
    from pptx.enum.shapes import MSO_SHAPE_TYPE
    shape = slide.shapes.add_shape(1, Inches(l), Inches(t), Inches(w), Inches(h))
    shape.fill.solid()
    shape.fill.fore_color.rgb = color
    shape.line.fill.background()
    return shape


# === SLIDE 1: 타이틀 ===
s = prs.slides.add_slide(BLANK)
set_bg(s)
add_rect(s, 0.6, 2.5, 0.05, 1.5, ACCENT)   # 액센트 라인
add_text(s, "프레젠테이션 타이틀", 0.9, 2.3, 11.5, 1.6,
         size=44, bold=True)
add_text(s, "부제 · 발표자 · 날짜", 0.9, 4.1, 8, 0.7,
         size=16, color=MUTED)


# === SLIDE 2: 빅 스탯 ===
s = prs.slides.add_slide(BLANK)
set_bg(s)
add_text(s, "핵심 수치", 0.6, 1.5, 12, 1.5,
         size=80, bold=True, color=ACCENT, align=PP_ALIGN.CENTER)
add_text(s, "수치 설명 텍스트", 0.6, 3.5, 12, 0.8,
         size=20, color=TEXT, align=PP_ALIGN.CENTER)
add_text(s, "출처: [소스명, 연도]", 0.6, 4.5, 12, 0.5,
         size=12, color=MUTED, align=PP_ALIGN.CENTER)


# === SLIDE 3: 투컬럼 ===
s = prs.slides.add_slide(BLANK)
set_bg(s)
add_text(s, "섹션 제목", 0.6, 0.4, 12, 0.8, size=28, bold=True, color=ACCENT)
# 왼쪽 카드
add_rect(s, 0.6, 1.4, 5.7, 5.2, SURFACE)
add_text(s, "항목 A", 0.9, 1.7, 5.1, 0.6, size=18, bold=True, color=ACCENT)
add_text(s, "항목 A에 대한 설명 내용", 0.9, 2.5, 5.1, 3.5, size=14)
# 오른쪽 카드
add_rect(s, 7.0, 1.4, 5.7, 5.2, SURFACE)
add_text(s, "항목 B", 7.3, 1.7, 5.1, 0.6, size=18, bold=True, color=ACCENT)
add_text(s, "항목 B에 대한 설명 내용", 7.3, 2.5, 5.1, 3.5, size=14)


# === SLIDE 4: 3열 그리드 ===
s = prs.slides.add_slide(BLANK)
set_bg(s)
add_text(s, "섹션 제목", 0.6, 0.4, 12, 0.8, size=28, bold=True, color=ACCENT)
for i, (title, desc) in enumerate([
    ("항목 1", "설명 텍스트"),
    ("항목 2", "설명 텍스트"),
    ("항목 3", "설명 텍스트"),
]):
    x = 0.5 + i * 4.3
    add_rect(s, x, 1.4, 4.0, 5.2, SURFACE)
    add_text(s, title, x + 0.3, 1.7, 3.4, 0.7, size=16, bold=True, color=ACCENT)
    add_text(s, desc, x + 0.3, 2.6, 3.4, 3.5, size=13)


# === SLIDE 5: 인용 ===
s = prs.slides.add_slide(BLANK)
set_bg(s, SURFACE)
add_rect(s, 0.6, 2.0, 0.07, 2.5, ACCENT)   # 인용 바
add_text(s, '"인용문 내용을 여기에 작성한다."',
         1.0, 1.8, 11.5, 2.5, size=24, color=TEXT)
add_text(s, "— 이름, 직책, 소속, 연도",
         1.0, 4.6, 11.5, 0.6, size=14, color=MUTED)


# === SLIDE 6: 클로징 ===
s = prs.slides.add_slide(BLANK)
set_bg(s, ACCENT)
add_text(s, "감사합니다", 0.6, 2.5, 12.2, 1.5,
         size=52, bold=True, color=RGBColor(0xFF, 0xFF, 0xFF),
         align=PP_ALIGN.CENTER)
add_text(s, "연락처 또는 CTA", 0.6, 4.3, 12.2, 0.8,
         size=18, color=RGBColor(0xFF, 0xFF, 0xFF, ),
         align=PP_ALIGN.CENTER)


prs.save("presentation.pptx")
print(f"완료: presentation.pptx ({len(prs.slides)}장)")
```

---

### 경로 B: PptxGenJS로 신규 제작

더 복잡한 레이아웃이 필요한 경우:

```bash
npm init -y && npm install pptxgenjs
```

```javascript
const pptx = require("pptxgenjs");
const pres = new pptx();

pres.defineLayout({ name: "WIDE", width: 13.33, height: 7.5 });
pres.layout = "WIDE";

// 타이틀 슬라이드
let slide = pres.addSlide();
slide.background = { color: "0F0F13" };

// 액센트 라인
slide.addShape(pres.ShapeType.rect, {
  x: 0.6, y: 2.5, w: 0.05, h: 1.5,
  fill: { color: "7C3AED" }, line: { type: "none" }
});

// 타이틀
slide.addText("프레젠테이션 타이틀", {
  x: 0.9, y: 2.3, w: 11.5, h: 1.6,
  fontSize: 44, bold: true, color: "E8E8F0",
  fontFace: "Calibri"
});

// 부제
slide.addText("부제 · 발표자 · 날짜", {
  x: 0.9, y: 4.1, w: 8, h: 0.7,
  fontSize: 16, color: "6B6B80"
});

// ⚠️ PptxGenJS 주의사항:
// - 색상에 "#" 접두사 사용 금지 ("7C3AED" O, "#7C3AED" X)
// - 옵션 객체를 여러 도형에 재사용 금지 (라이브러리가 객체를 변경함)
// - 8자 hex로 투명도 인코딩 금지

await pres.writeFile({ fileName: "presentation.pptx" });
```

---

### 경로 C: 기존 PPTX 편집

```bash
# 1. 현재 내용 추출
python -m markitdown existing.pptx

# 2. 썸네일로 레이아웃 분석
python thumbnail.py existing.pptx

# 3. XML 언팩
python unpack.py existing.pptx unpacked/

# 4. 슬라이드 추가/삭제/순서 변경 (Edit 도구 사용)
# 내용 수정 전에 구조 작업 완료

# 5. XML 직접 편집 (Edit 도구로 정밀 수정)
# sed나 Python 스크립트 대신 Edit 도구 사용

# 6. 재패키징
python pack.py unpacked/ output.pptx
```

---

## 시각 QA — 썸네일 검수 (필수)

**반드시 실행. 생략 금지.**

```bash
# LibreOffice + Poppler 설치 (미설치 시)
apt-get install -y libreoffice poppler-utils 2>/dev/null || true

# PPTX → PDF → PNG 변환
libreoffice --headless --convert-to pdf presentation.pptx
pdftoppm -r 150 -png presentation.pdf thumbnails/slide
```

```python
# Python 썸네일 생성
import subprocess, os

def generate_thumbnails(pptx_path, out_dir="thumbnails"):
    os.makedirs(out_dir, exist_ok=True)
    subprocess.run(["libreoffice", "--headless", "--convert-to", "pdf",
                    "--outdir", out_dir, pptx_path], check=True)
    pdf = os.path.join(out_dir, os.path.basename(pptx_path).replace(".pptx", ".pdf"))
    subprocess.run(["pdftoppm", "-r", "150", "-png", pdf,
                    os.path.join(out_dir, "slide")], check=True)
    print(f"썸네일 생성 완료: {out_dir}/")

generate_thumbnails("presentation.pptx")
```

### 검수 체크리스트

각 슬라이드 썸네일을 보며 확인:

| 항목 | 확인 사항 |
|------|---------|
| 텍스트 오버플로우 | 텍스트가 슬라이드 경계 밖으로 넘치는지 |
| 요소 겹침 | 도형/텍스트박스가 의도치 않게 겹치는지 |
| 저대비 | 배경 위 텍스트 가독성 |
| 플레이스홀더 | "Click to add title" 등 기본 텍스트 잔존 여부 |
| 정렬 | 요소들이 그리드에 맞게 정렬됐는지 |
| 폰트 크기 | 본문 14pt 미만 없는지 |
| 빈 슬라이드 | 비주얼 없이 텍스트만 있는 슬라이드 |
| 디자인 일관성 | 전체 슬라이드의 스타일이 통일됐는지 |

**문제 발견 시 즉시 수정 후 썸네일 재생성. 클린할 때까지 반복.**

---

## Wrap-up

1. **출력 파일**: `.pptx` 경로
2. **슬라이드 수**: 총 N장
3. **디자인 요약**: 컬러 팔레트, 폰트, 레이아웃 종류
4. **QA 결과**:
   - ✅/‼️ 썸네일 생성 완료
   - ✅/‼️ 텍스트 오버플로우 없음
   - ✅/‼️ 요소 겹침 없음
   - ✅/‼️ 디자인 일관성 유지
   - ✅/‼️ 모든 슬라이드에 비주얼 포함
5. **열기**: `open presentation.pptx`
