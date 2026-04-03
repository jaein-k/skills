---
name: ppt-maker
description: |
  Create, edit, or convert PowerPoint (.pptx) files with professional design quality.
  Use when the user wants an actual .pptx file (not a web presentation), needs to edit
  an existing PowerPoint, or when the ppt-team orchestrator requests PPTX output.
  Trigger: "pptx 만들어줘", "파워포인트", "PPT 파일", "edit pptx", ".pptx"
---

# PPT Maker Skill — PowerPoint Creation

Create, edit, and enhance PowerPoint (.pptx) files with distinctive design.
**Your first render is almost never correct** — always run a visual QA cycle.

---

## Core Tools

| Task | Command |
|------|---------|
| Extract text from PPTX | `python -m markitdown presentation.pptx` |
| Generate slide thumbnails | `python scripts/thumbnail.py presentation.pptx` |
| Unpack raw XML | `python scripts/office/unpack.py presentation.pptx unpacked/` |
| Create from scratch | PptxGenJS (Node.js) |
| Create from scratch (Python) | python-pptx |

---

## Design Principles — No Boring Slides

### Color Strategy
Pick a topic-specific palette:
- **60-70%** dominant color (backgrounds, large areas)
- **20-30%** supporting tone (cards, dividers)
- **10%** sharp accent (CTAs, highlights, key numbers)

Examples by topic:
- Tech/AI → Dark navy + electric blue/purple
- Finance → Deep slate + gold
- Health → Clean white + teal/green
- Creative → Off-white + terracotta/sage

### Typography
- Title slides: 40-48pt, bold, distinctive font
- Section headers: 32-36pt
- Body text: 14-16pt (never smaller — it must be readable projected)
- Use font pairings: display header + clean body

### Layout Variety (rotate across slides)
- **Title slide**: Full-bleed color with large centered type
- **Two-column**: Text left, visual right (or data vs. insight)
- **Grid**: 2×2 or 3×1 icon+text cards
- **Half-bleed image**: Image fills 40% of slide, text fills rest
- **Big stat**: Oversized number + short label
- **Quote**: Full-slide quote with attribution

### Visual Rule
Every slide must have at least one visual element:
- Icons, charts, images, shapes, diagrams, or data visualization
- **No text-only slides**

---

## Workflow

Make a todo list and work through each step.

### 1. Determine Task Type

- **Creating from scratch** → Go to Step 2
- **Editing existing PPTX** → Go to Step 3
- **Reading/extracting content** → Go to Step 4

### 2. Create from Scratch

#### Option A: python-pptx (Python, recommended for structured content)

Install if needed:
```bash
pip install python-pptx pillow --quiet
```

Basic creation script:
```python
from pptx import Presentation
from pptx.util import Inches, Pt, Emu
from pptx.dml.color import RGBColor
from pptx.enum.text import PP_ALIGN
import copy

# Slide dimensions (16:9 widescreen)
prs = Presentation()
prs.slide_width = Inches(13.33)
prs.slide_height = Inches(7.5)

# Color palette
BG_COLOR    = RGBColor(0x0F, 0x0F, 0x13)  # dark background
TEXT_COLOR  = RGBColor(0xE8, 0xE8, 0xF0)  # light text
ACCENT      = RGBColor(0x7C, 0x3A, 0xED)  # purple accent

def add_bg(slide, color=BG_COLOR):
    """Fill slide background with solid color."""
    fill = slide.background.fill
    fill.solid()
    fill.fore_color.rgb = color

def add_textbox(slide, text, left, top, width, height,
                font_size=24, bold=False, color=TEXT_COLOR, align=PP_ALIGN.LEFT):
    txBox = slide.shapes.add_textbox(
        Inches(left), Inches(top), Inches(width), Inches(height))
    tf = txBox.text_frame
    tf.word_wrap = True
    p = tf.paragraphs[0]
    p.alignment = align
    run = p.add_run()
    run.text = text
    run.font.size = Pt(font_size)
    run.font.bold = bold
    run.font.color.rgb = color
    return txBox

def add_rect(slide, left, top, width, height, color=ACCENT):
    shape = slide.shapes.add_shape(
        1,  # MSO_SHAPE_TYPE.RECTANGLE
        Inches(left), Inches(top), Inches(width), Inches(height))
    shape.fill.solid()
    shape.fill.fore_color.rgb = color
    shape.line.fill.background()
    return shape

# --- SLIDE 1: Title ---
slide_layout = prs.slide_layouts[6]  # blank layout
slide = prs.slides.add_slide(slide_layout)
add_bg(slide)
add_rect(slide, 0.6, 2.5, 0.06, 1.2, ACCENT)  # accent line
add_textbox(slide, "PRESENTATION TITLE", 0.9, 2.4, 11, 1.5,
            font_size=44, bold=True)
add_textbox(slide, "Subtitle · Author · Date", 0.9, 4.2, 8, 0.6,
            font_size=16, color=RGBColor(0x6B, 0x6B, 0x80))

# --- SLIDE 2: Section Header ---
slide = prs.slides.add_slide(prs.slide_layouts[6])
add_bg(slide, RGBColor(0x1A, 0x1A, 0x24))
add_textbox(slide, "01", 0.6, 0.8, 3, 1.5,
            font_size=80, bold=True, color=ACCENT)
add_textbox(slide, "SECTION TITLE", 0.6, 2.8, 12, 1,
            font_size=36, bold=True)

# --- SLIDE 3: Two-Column Content ---
slide = prs.slides.add_slide(prs.slide_layouts[6])
add_bg(slide)
add_textbox(slide, "Slide Title", 0.6, 0.4, 12, 0.8, font_size=28, bold=True)
add_rect(slide, 0.6, 1.4, 5.5, 5.0, RGBColor(0x1A, 0x1A, 0x24))  # left card
add_rect(slide, 7.2, 1.4, 5.5, 5.0, RGBColor(0x1A, 0x1A, 0x24))  # right card
add_textbox(slide, "Point A", 0.9, 1.7, 5, 0.6, font_size=18, bold=True, color=ACCENT)
add_textbox(slide, "Description of point A goes here.", 0.9, 2.4, 5, 3, font_size=14)
add_textbox(slide, "Point B", 7.5, 1.7, 5, 0.6, font_size=18, bold=True, color=ACCENT)
add_textbox(slide, "Description of point B goes here.", 7.5, 2.4, 5, 3, font_size=14)

# Save
prs.save("presentation.pptx")
print("Saved: presentation.pptx")
```

#### Option B: PptxGenJS (Node.js, better for complex layouts)

Install:
```bash
npm init -y && npm install pptxgenjs
```

Basic usage:
```javascript
const pptx = require("pptxgenjs");
const pres = new pptx();

// 16:9 layout
pres.defineLayout({ name: "WIDESCREEN", width: 13.33, height: 7.5 });
pres.layout = "WIDESCREEN";

// Title slide
let slide = pres.addSlide();
slide.background = { color: "0F0F13" };
slide.addText("PRESENTATION TITLE", {
  x: 0.9, y: 2.4, w: 11, h: 1.5,
  fontSize: 44, bold: true, color: "E8E8F0",
  fontFace: "Calibri"
});
slide.addShape(pres.ShapeType.rect, {
  x: 0.6, y: 2.5, w: 0.06, h: 1.2,
  fill: { color: "7C3AED" }, line: { type: "none" }
});

await pres.writeFile({ fileName: "presentation.pptx" });
console.log("Saved: presentation.pptx");
```

### 3. Edit Existing PPTX

First, extract and analyze the content:
```bash
python -m markitdown presentation.pptx
```

For structural analysis, generate thumbnails (Step 5 first), then:
- Identify slides needing redesign
- Use python-pptx to modify specific shapes/text
- Preserve existing template styles where appropriate

```python
from pptx import Presentation

prs = Presentation("existing.pptx")

# Iterate slides and shapes
for i, slide in enumerate(prs.slides):
    print(f"\n--- Slide {i+1} ---")
    for shape in slide.shapes:
        if shape.has_text_frame:
            print(f"  [{shape.shape_type}] {shape.text[:80]}")

prs.save("modified.pptx")
```

### 4. Extract Text Content

```bash
# Install markitdown with pptx support
pip install "markitdown[pptx]" --quiet

# Extract
python -m markitdown presentation.pptx
```

### 5. Visual QA — Generate Thumbnails

**Always run this before declaring success.**

Install dependencies:
```bash
pip install pillow --quiet
# LibreOffice for conversion (if not installed)
apt-get install -y libreoffice poppler-utils 2>/dev/null || brew install libreoffice poppler 2>/dev/null || true
```

Convert to images:
```bash
# Convert PPTX → PDF → PNG thumbnails
libreoffice --headless --convert-to pdf presentation.pptx
pdftoppm -r 150 presentation.pdf slide
# Outputs: slide-1.ppm, slide-2.ppm, ...
```

Or use Python:
```python
from PIL import Image
import subprocess, os, glob

def generate_thumbnails(pptx_path, output_dir="thumbnails"):
    os.makedirs(output_dir, exist_ok=True)
    # Convert to PDF first
    subprocess.run(["libreoffice", "--headless", "--convert-to", "pdf",
                    "--outdir", output_dir, pptx_path], check=True)
    pdf_path = os.path.join(output_dir,
                            os.path.basename(pptx_path).replace(".pptx", ".pdf"))
    # Convert PDF pages to PNG
    subprocess.run(["pdftoppm", "-r", "150", "-png", pdf_path,
                    os.path.join(output_dir, "slide")], check=True)
    pngs = sorted(glob.glob(os.path.join(output_dir, "slide*.png")))
    print(f"Generated {len(pngs)} thumbnails in {output_dir}/")
    return pngs

generate_thumbnails("presentation.pptx")
```

### 6. Visual Inspection Checklist

Review each thumbnail and fix all issues:

| Issue | What to look for |
|-------|-----------------|
| Text overflow | Text cut off at slide edges |
| Overlapping elements | Shapes/text boxes overlapping unintentionally |
| Low contrast | Text hard to read on background |
| Placeholder text | "Click to add title" still visible |
| Alignment | Elements not aligned to grid |
| Font size | Body text smaller than 14pt |
| Empty slides | Slides with no visual content |
| Inconsistent style | Slides that don't match the design system |

**Fix all issues and regenerate thumbnails. Repeat until clean.**

### 7. Final Save and Report

```python
prs.save("final_presentation.pptx")
print(f"Slides: {len(prs.slides)}")
print(f"File size: {os.path.getsize('final_presentation.pptx') / 1024:.1f} KB")
```

---

## Wrap-up

Provide a final summary:

1. **Output file**: Full path to `.pptx`
2. **Slide count**: Total slides created
3. **Design summary**: Color palette used, font choices, layout types
4. **QA results**:
   - ✅/‼️ Thumbnails generated
   - ✅/‼️ No text overflow
   - ✅/‼️ No overlapping elements
   - ✅/‼️ Consistent design system
   - ✅/‼️ All slides have visual content
5. **How to open**: `open presentation.pptx` or share the file
