# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Talha Khan's personal portfolio: a single-file static site (`index.html`, all CSS/JS inline, no build step, no dependencies) plus a resume PDF (`Talha_Khan_Resume.pdf`) that is **generated** by `scripts/generate_resume.py` (reportlab). The site's "Download Resume" buttons link straight to that PDF. `README.md`, `firstpython` and `Jupyter_Notebook (1).ipynb` are unrelated leftovers.

There are no tests, linters or package manifest.

## Deployment (easy to get wrong)

GitHub Pages (https://talhakhan9344.github.io/talhaportfolio/) builds from the branch **`claude/personal-portfolio-website-5zpGV`**, not `main`. Pushing only to `main` does not change the live site. The owner's workflow is to commit on `main`, then push the same commit to both:

```bash
git push origin main
git push origin main:claude/personal-portfolio-website-5zpGV
```

Pages serves the whole repo root, so anything committed there (including this file and `scripts/`) becomes publicly reachable once pushed to the deploy branch.

## Commands

```bash
python3 -m http.server 8000                 # preview site at localhost:8000
python3 scripts/generate_resume.py          # rebuild Talha_Khan_Resume.pdf; prints "pages: N"
pdftotext -layout Talha_Khan_Resume.pdf -   # check the PDF text (poppler-utils)
pdftoppm -png -r 100 Talha_Khan_Resume.pdf /tmp/resume   # render pages to look at them
rm -rf scripts/__pycache__                  # before committing
```

Always regenerate and commit the PDF together with any change to the generator, and confirm it still prints `pages: 2`.

## index.html architecture

- One ~320 KB file because the headshot is a base64 `<img>` on a single ~250 KB line (around the hero). Never `sed -n` or Read a range that includes it; use `grep -n` or `awk 'length($0)<400'` to inspect.
- Sections in order: hero → metrics strip → trust strip → `#about` → `#experience` → `#skills` → `#certifications` → `#education` → `#contact`. Nav links are hardcoded anchors.
- Experience is a `.timeline` of `.timeline-item`s, one per employer/role. The Innovatix item also contains `.case-study` accordions (OpenParser AI, Innovatix ATS) toggled by `toggleCaseStudy()`; `data-case` is just a label, nothing depends on it.
- Two separate animated-counter systems, both counting 0 → target on scroll via IntersectionObserver:
  - `.counter` (hero metric tiles): only the number is animated; the suffix (`%`, `M+`, `%+`) is a static sibling `.metric-suffix` span, so edit the suffix in the HTML.
  - `.inline-counter` (numbers inside prose): reads `data-target`, `data-prefix`, `data-suffix`.
  - Screenshots taken within ~2 s of scrolling show mid-animation numbers; wait before concluding a value is wrong.
- Scroll-reveal is the `.reveal` / `.reveal-delay-N` classes. The contact form posts via `fetch` to formsubmit.co.
- Visual helpers live in the `<style>` block using the `--navy/--gold/...` custom properties; new UI should reuse existing classes (`.cert-card`, `.tl-badge`, `.metric-sublabel`, ...).

## scripts/generate_resume.py

All resume content is hard-coded inside `main()`; `Doc` is a small layout helper over reportlab's canvas (manual y-cursor, `need(h)` triggers a page break). Things that have bitten before:

- `d.line()` draws a single unwrapped line. Anything that could exceed the 506 pt content width must use `d.para()` (wraps) or it silently runs off the page.
- PDF word-spacing (`Tw`) persists across text objects; `_text()` must always call `setWordSpace()` (including 0) or justified-paragraph spacing leaks into later lines.
- The layout is tuned to land on exactly 2 pages at 10 pt with tight margins (`TOP_Y`/`BOTTOM_Y`) and a two-column certifications block (`bullets_two_col`). Adding content can spill a few lines onto page 3; the shortfall can be measured by wrapping `Doc.need` to print `y` at each page break.
- Section order is Summary → Technical Skills → Core Competencies → Career Highlights → Experience → Education → Certifications. There is deliberately no Languages or Early Career section.

## Content rules (site and resume must stay identical)

The website and resume are meant to state the same facts in the same words; when editing one, edit the other. Rules the owner has set that are not obvious from the code:

- Identity is **Technical Project Manager** only: no "builder", "operator" or "vibe coding" language (say "AI-assisted development"). Job titles and employment dates must match what HR would verify. Do not re-add client names (descriptors stay anonymized).
- Employers, reverse chronological: Innovatix Technology Partners (TPM, Jul 2025 – present), ASI (Scrum Master, Jun 2024 – Jun 2025), Macrosoft (TPM Jan 2019 – Jun 2024, Cinnova consulting concurrent Nov 2021 – Jan 2023, Data Scientist Jul – Dec 2018).
- Attribution of numbers: $6.5M+ managed, $4.5M+ account growth, 33% velocity, 3–5 project portfolio → Macrosoft. 47% faster delivery, 4 direct / 10+ indirect reports, 1,000+ resumes parsed, 30+ AI agents → Innovatix. "20%+ under budget" is cross-career. Do not highlight total tenure.
- Innovatix ATS is internal and "heading to market": never claim external customers, revenue or a completed launch.
- No team-location naming (say "international, cross-border teams"), no Hybrid/Remote/Onsite qualifiers, no city/state shown for ASI or Macrosoft.
- Never invent metrics, tools or dates. If a number or fact is not already in the repo, ask the owner.
