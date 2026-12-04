# Professional CV — Elon Musk 1-Page Standard

A minimalist, ATS-friendly, single-page professional CV template built around **Elon Musk's resume and hiring standards**:

1. **Strict 1-Page Rule**: High signal-to-noise ratio. Everything fits on a single US Letter / A4 page.
2. **Evidence of Exceptional Ability**: Every bullet highlights a hard problem solved from first principles, ownership, and measurable impact (`Action + Problem + Metric`).
3. **Zero Fluff**: No headshots, no skill-percentage bars, no vague buzzwords.
4. **Dual Format**:
   - **HTML/CSS (`index.html`, `styles.css`)**: Live web version ready for GitHub Pages and 1-click browser **Print / Save as PDF** (`@media print` calibrated for 1 page).
   - **LaTeX (`latex/cv.tex`)**: Industry-standard, ATS-optimized `.tex` source compiled automatically via GitHub Actions.

## Repository Structure

```text
.
├── index.html                  # 1-page web CV (GitHub Pages ready)
├── styles.css                  # Print-calibrated 1-page stylesheet
├── latex/
│   ├── cv.tex                  # ATS-optimized LaTeX CV source
│   └── build-cv.yml.example    # Optional GitHub Actions workflow (move to .github/workflows/build-cv.yml)
└── .gitignore
```

## Quick Start

### Option 1: HTML/CSS -> PDF (Fastest)
1. Edit your details in [`index.html`](index.html).
2. Open `index.html` in Chrome/Edge/Firefox.
3. Click **Print / Save as PDF** (or press `Ctrl+P` / `Cmd+P`), select **Save as PDF**, ensure **Headers and footers** is unchecked, and save.

### Option 2: LaTeX -> PDF (Local or GitHub Actions)
1. Edit your details in [`latex/cv.tex`](latex/cv.tex).
2. To compile locally:
   ```bash
   pdflatex -output-directory=latex latex/cv.tex
   ```
3. To auto-compile on GitHub Actions, move `latex/build-cv.yml.example` to `.github/workflows/build-cv.yml` (requires the `workflow` OAuth scope if pushing via CLI, or add it via the GitHub Web UI).

## Writing Bullets That Pass the Bar

- **Weak**: *"Responsible for backend APIs and helped the team improve performance."*
- **Strong**: *"Re-architected core data ingestion pipeline from scratch, cutting p99 latency by **68%** (420ms to 135ms) and saving **$180K/year** in cloud compute."*

Keep every line concrete, verifiable, and focused on outcomes.
