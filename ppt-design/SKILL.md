---
name: ppt-design
description: |
  Create a visually stunning web presentation (Reveal.js) from structured content.
  Use when the user wants a beautiful, browser-based slideshow with distinctive design,
  or when the ppt-team orchestrator requests a web presentation output.
  Trigger: "웹 프레젠테이션", "HTML 슬라이드", "디자인 예쁘게", "Reveal.js", "web slides"
---

# PPT Design Skill — Web Presentation

Create production-grade, visually distinctive web presentations using Reveal.js.
This skill prioritizes bold aesthetics over generic AI-generated design.

---

## Design Philosophy

Before writing a single line of code, establish a **clear aesthetic direction**:

- **Purpose**: Is this corporate, academic, creative, technical?
- **Tone**: Bold/dramatic? Clean/minimal? Warm/friendly? Dark/techy?
- **Differentiation**: What makes this presentation memorable?

> "Bold maximalism and refined minimalism both work — the key is intentionality."
> Generic purple gradients, Arial/Inter fonts, and cookie-cutter layouts are forbidden.

---

## Workflow

Make a todo list and work through each step.

### 1. Analyze Content

Review the slide content provided (from ppt-team or the user directly):
- Count slides, identify slide types (title, section, content, closing)
- Note key data, quotes, or visuals that need emphasis
- Determine the topic's natural aesthetic (e.g., tech → dark/neon, healthcare → clean/blue)

### 2. Choose Design Direction

Pick ONE of these aesthetic directions and commit fully:

| Direction | Typography | Color | Motion |
|-----------|-----------|-------|--------|
| **Dark Techy** | Mono/slab serif | Dark bg + neon accent | Fast reveals, glitch |
| **Bold Editorial** | Display + serif | High contrast B&W + one accent | Slide wipes, oversized type |
| **Refined Minimal** | Geometric sans | Off-white + single muted accent | Subtle fades, breathe |
| **Warm Creative** | Handwritten + humanist | Warm paper tones + earthy accent | Organic motions |
| **Corporate Sharp** | Clean sans | Navy/slate + gold or teal | Crisp, fast transitions |

Document the chosen direction in a comment at the top of the HTML file.

### 3. Select Fonts

Use Google Fonts. **Never use Arial, Inter, Helvetica, or system fonts.**

Recommended pairings:
- Display/title: `Playfair Display`, `Bebas Neue`, `Space Grotesk`, `DM Serif Display`, `Syne`
- Body: `DM Sans`, `Outfit`, `Lato`, `Source Sans 3`

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=DM+Sans:wght@300;400&display=swap" rel="stylesheet">
```

### 4. Define Color System

Use CSS variables. One dominant color (60-70%), 1-2 supporting, one sharp accent.

```css
:root {
  --bg:       #0f0f13;   /* dominant */
  --surface:  #1a1a24;   /* supporting */
  --text:     #e8e8f0;   /* text */
  --muted:    #6b6b80;   /* secondary text */
  --accent:   #7c3aed;   /* sharp accent — one only */
  --accent2:  #06b6d4;   /* optional second accent */
}
```

### 5. Build the HTML Presentation

Generate a **single self-contained `index.html`** using Reveal.js 5:

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>[PRESENTATION TITLE]</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=DM+Sans:ital,wght@0,300;0,400;1,300&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5/dist/reveal.css" />
  <!-- Choose theme: black, white, league, beige, sky, night, serif, simple, solarized, moon, dracula -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5/dist/theme/black.css" />
  <style>
    /* === DESIGN SYSTEM === */
    :root {
      --bg: #0f0f13;
      --surface: #1a1a24;
      --text: #e8e8f0;
      --muted: #6b6b80;
      --accent: #7c3aed;
    }

    .reveal {
      font-family: 'DM Sans', sans-serif;
      font-size: 18px;
      background: var(--bg);
    }

    /* Title slides */
    .reveal .slide-title h1 {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: 3.2em;
      line-height: 1.05;
      letter-spacing: -0.02em;
      color: var(--text);
    }

    /* Section slides */
    .reveal h2 {
      font-family: 'Syne', sans-serif;
      font-size: 1.8em;
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    /* Body text */
    .reveal p, .reveal li {
      color: var(--text);
      line-height: 1.7;
      font-weight: 300;
    }

    /* Accent line */
    .accent-line {
      width: 60px;
      height: 4px;
      background: var(--accent);
      margin: 1em 0;
    }

    /* Two-column layout */
    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2em;
      text-align: left;
    }

    /* Stat/number highlight */
    .big-stat {
      font-family: 'Syne', sans-serif;
      font-size: 4em;
      font-weight: 800;
      color: var(--accent);
      line-height: 1;
    }

    /* Quote block */
    blockquote {
      border-left: 4px solid var(--accent);
      padding-left: 1em;
      font-style: italic;
      color: var(--muted);
    }

    /* Slide number */
    .reveal .slide-number {
      color: var(--muted);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.8em;
    }

    /* Progress bar color */
    .reveal .progress {
      color: var(--accent);
    }

    /* Fragment animations */
    .reveal .fragment.fade-up { transform: translateY(20px); }
  </style>
</head>
<body>
<div class="reveal">
  <div class="slides">

    <!-- SLIDE 1: Title -->
    <section class="slide-title" data-background-color="var(--bg)">
      <div class="accent-line"></div>
      <h1>Presentation<br/>Title Here</h1>
      <p style="color: var(--muted); margin-top: 1em;">Subtitle · Date · Author</p>
    </section>

    <!-- SLIDE 2: Agenda / Table of Contents -->
    <section>
      <h2>Agenda</h2>
      <div class="accent-line"></div>
      <ul>
        <li class="fragment">Topic 1</li>
        <li class="fragment">Topic 2</li>
        <li class="fragment">Topic 3</li>
      </ul>
    </section>

    <!-- SLIDE 3: Two-Column Content -->
    <section>
      <h2>Section Title</h2>
      <div class="two-col">
        <div>
          <p>Left column content goes here.</p>
        </div>
        <div>
          <p>Right column content goes here.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 4: Data / Stats -->
    <section>
      <h2>Key Numbers</h2>
      <div class="two-col" style="margin-top: 1em;">
        <div>
          <div class="big-stat">83%</div>
          <p style="color: var(--muted); font-size: 0.9em;">Description of stat</p>
        </div>
        <div>
          <div class="big-stat">2.4x</div>
          <p style="color: var(--muted); font-size: 0.9em;">Description of stat</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 5: Quote -->
    <section>
      <blockquote style="font-size: 1.4em; max-width: 80%; margin: 0 auto;">
        "Insert impactful quote here."
      </blockquote>
      <p style="color: var(--muted); margin-top: 1em;">— Source</p>
    </section>

    <!-- SLIDE 6: Closing -->
    <section class="slide-title" data-background-color="var(--accent)">
      <h1 style="color: white;">Thank You</h1>
      <p style="color: rgba(255,255,255,0.8);">Contact info or CTA here</p>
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
    transition: 'fade',       // none/fade/slide/convex/concave/zoom
    transitionSpeed: 'fast',
    backgroundTransition: 'fade',
    plugins: [RevealNotes, RevealHighlight],
    // Keyboard shortcuts: F=fullscreen, S=speaker notes, Esc=overview
  });
</script>
</body>
</html>
```

### 6. Fill in Actual Content

Replace all placeholder text with the actual slide content:
- Map each piece of content to the most suitable slide layout
- Use `.fragment` for progressive reveals on bullet points
- Add `data-background-color` on section headers for visual breaks
- Every slide must have a visual element — never plain text only

### 7. QA Checklist

Before finishing, verify:
- [ ] Font loads correctly (check network tab or open in browser)
- [ ] All slides have visual hierarchy (not just a wall of text)
- [ ] Color contrast is accessible (text readable on background)
- [ ] Slide count is appropriate (7-15 slides for most presentations)
- [ ] Speaker notes added for key slides (`<aside class="notes">`)
- [ ] Title and closing slides are visually distinct
- [ ] No placeholder text remains

### 8. Serve for Preview

```bash
python -m http.server 8080 --directory /path/to/output/
```

Open `http://localhost:8080` in browser.

**Keyboard shortcuts:**
| Key | Action |
|-----|--------|
| `→` / `Space` | Next |
| `←` | Previous |
| `F` | Fullscreen |
| `S` | Speaker notes |
| `Esc` | Overview |

---

## Wrap-up

Provide a final summary with:
1. **Output**: Full path to `index.html`
2. **Design direction chosen** and why
3. **Slide count** and structure overview
4. **Checklist results**: ✅/‼️ for each QA item
5. **Preview command**: `python -m http.server 8080 --directory [path]`
6. Note: file is self-contained and shareable as-is
