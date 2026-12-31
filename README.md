# Job Application CV & Cover Letter Agent Workflow

A reusable LaTeX + AI agent workflow for tailoring your CV and writing a cover letter for one job application at a time, keeping both on a single git branch named after the company and role. Your repository ends up with multiple branches — one per application — while your local folder always holds one active CV and cover letter that you can edit or switch between branches at any time.

Inside the repo is the **`job-application`** skill (`.agents/skills/job-application/SKILL.md`). Just invoke it (or mention `@SKILL.md` / `job-application`) with a job posting, company name, and role, and it runs the whole process for you.

Works for any software engineering track (backend, frontend, full-stack, DevOps/cloud, mobile, data, QA, etc.) and auto-detects any `.tex` / `.pdf` filenames in `cv/`.

## What the Skill Does

- **Auto-detects your repo and files:** Finds the git root, base branch (`main` or `master`), and any `.tex` / `.pdf` filenames inside `cv/`.
- **Stays strictly factual:** Only uses facts from your CV and what you tell it. Never invents employers, projects, tools, dates, or metrics — missing facts are marked with `[ADD: ...]` and asked directly.
- **Enforces plain, concrete writing:** Uses `Action + Technology + Impact` bullets (with real numbers when available and selective bolding for a 15-second scan), and checks against banned buzzwords, filler tails, em dashes, repeated phrases (including keeping `hands-on` out of the CV summary), and poor bullet hygiene (distinct simple action verbs, concise 70–180 character bullets, no semicolons, consistent punctuation) using `plain-writing.md`, `cover-letter-style.md`, and your personal `avoid-list.md`.
- **Checks grammar, spelling, and tense:** Proofreads both documents line by line for spelling errors, missing articles (`a`/`an`/`the`), parallel list phrasing, and consistent verb tenses without altering facts.
- **Compiles and runs ATS & layout checks:** Compiles with `lualatex`, catches non-breaking hyphens (U+2011), verifies clean contact parsing (intact phone digits and spaced `\enspace \textbar \enspace` separators), checks text extraction order with `pdftotext`, verifies LaTeX special-character escaping, and enforces 1-page CV layout guardrails (`\par` bullet leading, uniform `\makebox` date alignment, `multicols{2}` certifications, and inline languages).
- **Uses a Classic cover letter layout:** Adjusts tone for **In-House** vs. **Recruitment Agency** postings, and generates a left-aligned, bullet-free, one-page cover letter with a frozen ordinal date (`DDth Month YYYY`), bold subject line, selective bolding on key CV terms, a plain-weight name-only signature, and a clear required-vs-optional field checklist (never inventing missing optional details).
- **Reviews honestly before every commit:** Before each approval gate, reports keyword matches (before/after for the CV), quotes the three weakest lines, checks the 15-second scan, runs a diff check, and verifies **Skill vs. Evidence** so unbacked skills in `Technical Skills` are flagged.
- **Preps you for interviews:** At Gate 2, generates two likely interview questions for each main claim in your cover letter, including a troubleshooting/lab incident question and a **STAR-L** learning angle.
- **Keeps Git clean and safe:** Works on a dedicated `<company>-<role>` branch per application, tracks both `.tex` and `.pdf` on that branch, never commits to `main`/`master`, and never pushes automatically.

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
- **LaTeX Workshop** it's an extension on the IDM
- **Perl** (https://strawberryperl.com/)
- **MiKTeX** (https://miktex.org/download)

📍( watch this video for installation )
>> https://youtu.be/4lyHIQl4VM8?si=Bb56sPbN4TKjgjn1 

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

