---
name: pptx-to-web
description: |
  Convert an uploaded PPTX file into a self-contained web presentation.
  Use when the user uploads or provides a .pptx file and wants it converted to HTML/CSS/JS,
  a web presentation, a browser-based slideshow, or mentions Reveal.js / web slides.
---

# PPTX to Web Presentation

Convert a `.pptx` file into a polished, self-contained HTML presentation powered by [Reveal.js](https://revealjs.com/).

## Overview

- Extracts slides, text, speaker notes, and images from the PPTX file using `python-pptx`
- Generates a single `index.html` file that runs entirely in the browser
- Supports keyboard navigation (arrow keys / Space), fullscreen (F), and speaker notes (S)

---

## Workflow

Make a todo list for all the tasks below and work through them one at a time.

### 1. Locate the PPTX File

Ask the user for the path to the `.pptx` file if it hasn't been provided.
Confirm the file exists before proceeding:

```bash
ls -lh /path/to/file.pptx
```

### 2. Install Dependencies

Install `python-pptx` if not already available:

```bash
pip install python-pptx --quiet
```

Verify the install:

```bash
python -c "import pptx; print('python-pptx', pptx.__version__)"
```

### 3. Extract Slide Content

Write and run a Python extraction script (`extract_pptx.py`) in the **same directory as the PPTX file**:

```python
import json, base64, os
from pptx import Presentation
from pptx.util import Pt
from pptx.enum.shapes import MSO_SHAPE_TYPE

def extract(pptx_path):
    prs = Presentation(pptx_path)
    slides = []

    for i, slide in enumerate(prs.slides):
        slide_data = {"index": i + 1, "title": "", "body": [], "notes": "", "images": []}

        for shape in slide.shapes:
            # Title
            if shape.has_text_frame and shape.shape_type != MSO_SHAPE_TYPE.PICTURE:
                lines = [p.text.strip() for p in shape.text_frame.paragraphs if p.text.strip()]
                if not slide_data["title"] and lines:
                    slide_data["title"] = lines[0]
                    slide_data["body"].extend(lines[1:])
                else:
                    slide_data["body"].extend(lines)

            # Images
            if shape.shape_type == MSO_SHAPE_TYPE.PICTURE:
                img = shape.image
                ext = img.ext
                b64 = base64.b64encode(img.blob).decode()
                slide_data["images"].append({"ext": ext, "data": b64})

        # Speaker notes
        if slide.has_notes_slide:
            notes_text = slide.notes_slide.notes_text_frame.text.strip()
            slide_data["notes"] = notes_text

        slides.append(slide_data)

    return slides

if __name__ == "__main__":
    import sys
    path = sys.argv[1]
    data = extract(path)
    out = os.path.join(os.path.dirname(path), "slides_data.json")
    with open(out, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    print(f"Extracted {len(data)} slides → {out}")
```

Run it:

```bash
python extract_pptx.py /path/to/file.pptx
```

Inspect the first few entries in `slides_data.json` to verify the extraction looks correct.

### 4. Generate the HTML Presentation

Write a Python generator script (`generate_html.py`) in the same directory:

```python
import json, os, sys

def build_slide_html(slide):
    parts = []

    # Images (shown first, centered)
    for img in slide.get("images", []):
        src = f"data:image/{img['ext']};base64,{img['data']}"
        parts.append(f'<img src="{src}" style="max-height:45vh;max-width:90%;object-fit:contain;" />')

    # Title
    if slide["title"]:
        parts.append(f'<h2>{slide["title"]}</h2>')

    # Body bullets
    if slide["body"]:
        items = "".join(f"<li>{line}</li>" for line in slide["body"])
        parts.append(f"<ul>{items}</ul>")

    # Speaker notes
    notes_html = ""
    if slide["notes"]:
        notes_html = f'<aside class="notes">{slide["notes"]}</aside>'

    inner = "\n".join(parts)
    return f"<section>\n{inner}\n{notes_html}\n</section>"

def generate(json_path):
    with open(json_path, encoding="utf-8") as f:
        slides = json.load(f)

    slides_html = "\n".join(build_slide_html(s) for s in slides)

    html = f"""<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Presentation</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5/dist/reveal.css" />
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5/dist/theme/white.css" />
  <style>
    .reveal ul {{ text-align: left; }}
    .reveal h2 {{ font-size: 1.6em; }}
    .reveal section img {{ border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,.15); }}
  </style>
</head>
<body>
  <div class="reveal">
    <div class="slides">
{slides_html}
    </div>
  </div>
  <script src="https://cdn.jsdelivr.net/npm/reveal.js@5/dist/reveal.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/reveal.js@5/plugin/notes/notes.js"></script>
  <script>
    Reveal.initialize({{
      hash: true,
      slideNumber: true,
      plugins: [RevealNotes]
    }});
  </script>
</body>
</html>"""

    out_path = os.path.join(os.path.dirname(json_path), "index.html")
    with open(out_path, "w", encoding="utf-8") as f:
        f.write(html)
    print(f"Generated → {out_path}")

if __name__ == "__main__":
    generate(sys.argv[1])
```

Run it:

```bash
python generate_html.py /path/to/slides_data.json
```

### 5. Preview the Presentation

Offer to serve it locally so the user can preview it immediately:

```bash
python -m http.server 8080 --directory /path/to/output/dir
```

Inform the user they can open `http://localhost:8080` in their browser.

**Keyboard shortcuts to share with the user:**
| Key | Action |
|-----|--------|
| `→` / `Space` | Next slide |
| `←` | Previous slide |
| `F` | Fullscreen |
| `S` | Speaker notes window |
| `Esc` | Slide overview |

### 6. Clean Up Temporary Files

Remove intermediate files unless the user wants to keep them:

```bash
rm extract_pptx.py generate_html.py slides_data.json
```

---

## Wrap-up

In your final message, provide:

1. **Output file**: Full path to `index.html`
2. **Slide count**: How many slides were converted
3. **Validation checklist**:
   - ✅/‼️ PPTX parsed successfully (note any slides with missing content)
   - ✅/‼️ Images extracted (count)
   - ✅/‼️ HTML file generated
   - ✅/‼️ Local preview server started (or instructions to start it)
4. **How to open**: e.g. `open index.html` or visit `http://localhost:8080`
5. **Note**: The file is fully self-contained — images are embedded as base64, so it can be shared as a single file.
