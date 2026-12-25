# Job Application CV & Cover Letter Skill

A reusable LaTeX + AI agent workflow for tailoring your CV and writing a cover letter for one job application at a time, keeping both on a single git branch named after the company and role.

Works for any software engineering track (backend, frontend, full-stack, DevOps/cloud, mobile, data, QA, etc.) and auto-detects any `.tex` / `.pdf` filenames in `cv/`.

## Structure

```text
.
├── .agents/skills/job-application/
│   ├── SKILL.md                          # Two-gate application workflow
│   └── references/
│       ├── plain-writing.md              # Concrete writing rules & banned buzzwords
│       ├── cover-letter-style.md         # Cover letter structure & tone guide
│       └── avoid-list.md                 # Your personal phrases to avoid & voice samples
└── cv/
    ├── .gitignore                        # Ignores LaTeX build artifacts & default PDFs
    ├── cv.tex                            # CV template (replace placeholders or use your own filename)
    └── cover_letter.tex                  # Cover letter template (replace placeholders or use your own filename)
```

## Prerequisites

- **Git** (initialized repository with a `main` or `master` base branch)
- **LaTeX** with `lualatex` (MiKTeX or TeX Live)
- Optional (for automated checks): `pdftotext` and `pdfinfo` (Poppler), `pdftoppm`

## Quick Start

1. Initialize git in your copy (if not already a repo) and make an initial commit on `main` or `master`.
2. Either edit `cv/cv.tex` and `cv/cover_letter.tex` with your real details, **or** drop in your own `.tex` files with any names (keep `cover` or `letter` in the cover letter filename so the skill detects both automatically).
3. Optionally add phrases you dislike and a few samples of your writing voice to `.agents/skills/job-application/references/avoid-list.md`.
4. Invoke the `job-application` skill with a job posting, company name, and role title.

## How the Workflow Works

1. **Step 1 — Tailor CV:** Aligns wording and keywords with the posting (using only facts already in your CV), compiles, runs plain-writing & ATS checks, and shows a review summary.
2. **Gate 1:** Waits for your explicit approval.
3. **Step 2 — Commit CV:** Creates a `<company>-<role>` branch and commits both `<cv>.tex` and `<cv>.pdf`.
4. **Step 3 — Cover Letter:** Writes a one-page cover letter strictly from the approved CV, compiles, verifies, and generates likely interview questions for each main claim.
5. **Gate 2:** Waits for your explicit approval.
6. **Step 4 — Commit Cover Letter:** Commits `<cover_letter>.tex` and `<cover_letter>.pdf` to the same branch. Nothing is ever pushed automatically.
