---
name: job-application
description: >-
  On-demand workflow for one job application: tailor the user's CV (.tex/.pdf),
  wait for approval, then write the cover letter from the approved CV, wait for
  approval again, and keep both on ONE git branch named after the company and
  role. Activate ONLY when the user explicitly mentions the job-application
  skill (or the old name, cv-tailor). Never activate on a general CV or cover
  letter question.
---

# Job Application: CV, then Cover Letter, one branch

Follow these steps whenever the user invokes this skill with a job posting.

## Config (edit defaults here only)

- **Repo root:** detect automatically with `git rev-parse --show-toplevel`.
- **Work dir:** `<repo-root>/cv` if that folder exists; otherwise `<repo-root>`.
- **Base branch:** detect the default branch (`main` or `master`) from the repo (`git symbolic-ref --short refs/remotes/origin/HEAD`, or whichever of `main`/`master` exists).
- **CV and cover letter files (auto-detected):**
  - Scan the work dir for `*.tex` files. Ignore temporary or backup files.
  - A `.tex` file whose name contains `cover` or `letter` (case-insensitive) is the **cover letter** (`<cover_letter>.tex` -> `<cover_letter>.pdf`).
  - The remaining `.tex` file is the **CV** (`<cv>.tex` -> `<cv>.pdf`).
  - If there are zero matching files, or more than one candidate for either role, stop and ask the user once which exact `.tex` filenames to use.
- **Compile** (run in the work dir): `lualatex --halt-on-error --interaction=nonstopmode <file>.tex`
  - If `lualatex` is not on `PATH`, check your TeX installation (e.g., MiKTeX or TeX Live) and ask the user for the path instead of hardcoding one.
- **Git:** always run git inside the detected repo root (`git -C <repo-root> ...`).
- **Branch name:** `<company>-<role>` in lowercase kebab-case, e.g. `acme-software-engineer-intern`.
- **Language:** respond to the user in the language they use (default: English). Everything written into the CV and cover letter is English unless the user explicitly asks for another language.

## Hard rules

- Facts come only from the CV `.tex` and from what the user says. Never invent employers, projects, numbers, tools or dates. If a fact is missing, write `[ADD: ...]` and ask the user.
- Ask before adding any technology or claim that is not already in the CV.
- Be honest, not flattering. If a part of the CV or letter is weak for this posting, say so. Label every guess `assumed`.
- Edit files in place. Never create copies like `*_acme_cv.tex`.
- Never edit the LaTeX preamble or contact info in the header block. Only the role subtitle line under the name may be adjusted if needed for the target role.
- Never commit to the base branch (`main`/`master`). Never push. Never force anything. Never run `git add .`; add files by name.
- No git command that changes state (`switch`, `commit`, `add`) before the user approves at Gate 1, except `git switch <base-branch>` at the start of Step 1 when the working tree is clean. Read-only commands (`status`, `log`, `diff`) are fine.
- Stop at each gate and wait for an explicit approval from the user.

## Step 0: Inputs

Need the job posting (text or link), the company, and the role. If any is missing, ask once, then continue. Also auto-detect `<cv>.tex` and `<cover_letter>.tex` from the work dir (ask once only if ambiguous). Note whether the posting is from a direct company (**In-House**) or a **Recruitment Agency**, and adjust the cover letter tone/length accordingly (Agency: shorter, exact match and availability first; In-House: company motivation, communication, and growth).

Research the company only to find one honest reason for "why this company", and only from the posting or the company's own site. If the posting is listed through an intermediary or aggregator without naming the employer, do not invent a reason about the intermediary; address `Dear <Platform> Hiring Team` and refer to the partner company neutrally.

## Step 1: CV

1. Read `references/plain-writing.md` and `references/avoid-list.md` first.
2. Run `git status --short` and `git branch --show-current`. If any files are changed, stop and ask. If the working tree is clean and the current branch is not `<base-branch>`, run `git switch <base-branch>` first so every application starts from the base branch.
3. Edit `<cv>.tex`: align wording and keywords with the posting and reorder sections, using only skills the user really has and following `plain-writing.md` and `avoid-list.md`.
4. Compile and verify (see Checks). Render pages with `pdftoppm` if the layout changed.
5. Run the Review (see below) on the CV.
6. Show a short summary of what changed and why, with the Review results.
7. **GATE 1: stop and wait for approval.**

## Step 2: After Gate 1, create the branch and commit the CV

1. If the current branch is `<base-branch>`: `git switch -c <branch>` (uncommitted work comes along). If it is another branch and not this application's branch, stop and ask.
2. `git add <cv>.tex` and `git add -f <cv>.pdf` (keep both `.tex` and `.pdf` tracked in git on the application branch).
3. `git commit -m "CV for <company> <role>"`. This first commit is a normal commit. Never use `--amend` on the first commit of a branch: it would rewrite the last commit that came from the base branch.

## Step 3: Cover letter

If the user explicitly says no cover letter is needed (e.g. "CV only"), skip Steps 3 and 4, show `git log --oneline <base-branch>..HEAD` and `git status --short`, and stop.

1. Read the approved `<cv>.tex`, the job posting, `references/cover-letter-style.md`, `references/plain-writing.md`, and `references/avoid-list.md`.
2. Edit the body of `<cover_letter>.tex` following the Classic letter layout (Sender block: Name, Location, Email, LinkedIn, GitHub, Phone; Date in `28th December 2026` ordinal format; optional Recipient block; bold Subject; Salutation; left-aligned paragraph Body with no bullets and selective bolding on key CV terms; plain-weight name-only Signature), the style guide, and plain-writing rules. Replace `Date: \today` (or the date placeholder) with the fixed creation date (e.g., `28th December 2026`) so the date stays frozen on future recompiles. Every sentence must trace back to the approved CV or to something the user said. Never invent missing optional fields; simply omit them and continue.
3. Compile and verify (see Checks, including the cover letter checks).
4. Run the Review (see below) on the letter.
5. Show:
   - a short summary of the letter,
   - the Review results,
   - two likely interview questions per main claim, including at least one troubleshooting/lab incident question (*"explain an issue you faced in a lab or project and how you diagnosed it"*) and one **Learning** angle (from STAR-L: what you learned or would do differently).
6. **GATE 2: stop and wait for approval.**

## Step 4: After Gate 2, commit the cover letter

1. `git add <cover_letter>.tex` and `git add -f <cover_letter>.pdf` (keep both `.tex` and `.pdf` tracked in git on the application branch).
2. `git commit -m "Cover letter for <company> <role>"` (a second, normal commit).
3. Show `git log --oneline <base-branch>..HEAD` and `git status --short`. Tell the user the branch holds the CV and cover letter, ready to push manually.

## Changes after approval

- Small fix to the latest commit, not pushed: `git commit --amend --no-edit` after staging the files.
- Already pushed: make a new commit instead.
- If the user changes the CV after Gate 2, redo Step 3 and say so.

## Review

Run before each gate, on the CV at Gate 1 and on the letter at Gate 2. Be direct; do not soften problems.

1. **Keywords.** List the posting's key skills and terms that appear and the ones that are missing. For the CV, show this before and after the edit. Missing terms the user does not have are only reported, never added.
2. **Weakest lines.** Quote the three weakest lines and say in one sentence why each is weak for this posting.
3. **15-second scan.** Read only the top third (CV summary, or the letter's first paragraph). It must name the role and the two strongest matches with the posting (using selective bolding on 3--5 key terms in the CV summary). If it does not, fix it or say why it cannot be fixed.
4. **Diff check.** List any new adjectives, verbs, or filler phrases added compared to `<base-branch>` (for the CV) or claims not in the CV (for the letter), and report any warnings from the plain-writing check.
5. **Skill vs. Evidence (CV only).** Check every tool listed in `Technical Skills` against `Experience`/`Training` and `Projects`. Flag any skill without supporting lab/project evidence and ask the user whether to keep it, back it with a real lab/project detail, or remove it (do not add a `Familiar with:` label automatically).

## Checks

Run these after every compile.

CV and cover letter (replace `<file>` with the detected `<cv>` or `<cover_letter>` stem):
- Compiler exit code is `0` and the log has no errors.
- No non-breaking hyphens (U+2011). They break keyword matching in ATS:
  `Select-String -Path .\<file>.tex -Pattern ([string][char]0x2011)` must return nothing.
- Text reads in the right order for an ATS: `pdftotext -layout <file>.pdf -` shows name, title, contacts, then the content, with no scrambled lines.
- **Contact-parse check:** inspect the top lines of `pdftotext -layout <file>.pdf -` to confirm the **full phone number** (all digits intact; avoid `\raisebox`, `\textls`, or `\space` inside phone numbers) and confirm email, LinkedIn, and GitHub URLs are separated from `|` by real spaces (not glued like `|your.email@example.com`). Use `\enspace \textbar \enspace` in headers instead of `\hspace{1pt} $|$ \hspace{1pt}`.
- **Bullet hygiene check (CV):**
  - Start every Experience/Training/Project bullet with a **distinct** simple action verb (never repeat the same starting verb across bullets when a plain alternative fits, and never start with a tool label like `Docker: built...`; avoid inflated thesaurus words like `forged` or `fashioned`).
  - Use `Action + Technology + Impact` (preferring real numbers when available, varying impact phrasing across bullets without reusing stock words).
  - Keep bullets concise (ideally 70--180 characters) with no semicolons (`;`).
  - Keep ending punctuation consistent across all bullets (all ending with a period, or none).
  - Do **not** add fake metrics, fake Work History, soft-skill buzzword stuffing, or fluff summary openers (like `enthusiastic`, `dedicated`, `accomplished`) just to satisfy generic online resume checkers.
- **CV layout guardrails (prevent recurring LaTeX regressions):**
  - **Page count (CV):** `pdfinfo <cv>.pdf | Select-String Pages` must show **1 page** (unless the user explicitly asks for 2).
  - **Visual check:** after any edit that changes line length, wrapping, or section order, render with `pdftoppm -png -r 150 <cv>.pdf "$env:TEMP\cv_preview"` and view the PNG to verify there are no overlaps, clipped text, cramped headings, or uneven gaps.
  - **Date style & baseline:** keep all dates in `Education` and `Experience`/`Training` identical (`\color{dark-grey}\small\textit{...}`) and aligned via `\makebox[\textwidth]{...}` (never mix `tabular*` with `\makebox`).
  - **Bullet leading & spacing:** keep `\item[--]{\small #1\par}` (never drop `\par` or wrap `\small{...}` around a trailing `\vspace{-...}`, otherwise wrapped-line spacing becomes wider than bullet-to-bullet spacing). Do not add local `\setlength{\topsep}` or `\setlength{\itemsep}` overrides inside individual entries; use `\resumeItemListStart` (`topsep=2pt, itemsep=1.5pt`) uniformly.
  - **Certifications (`multicols{2}`):** keep the two-column `itemize` inside `\begin{multicols}{2}` so adding or removing items automatically rebalances; never replace it with a rigid `tabular`.
  - **Languages & Summary spacing:** keep `Languages` inline separated by `\enspace \textbar \enspace` (not stretched with `\hfill`), and keep visible breathing room under section rules (`\titlespacing*{\section}` and `\vspace{2pt}` under `Summary`).
  - **Word / `.docx` note:** if an employer asks for `.docx`, export/convert from the same verified text and re-check formatting afterwards.
- LaTeX special characters in text are escaped: `\&`, `\%`, `\$`, `\#`, `\_`.
- **Grammar, spelling, and tense check:** proofread the full document line by line for spelling, missing articles (`a`/`an`/`the`), parallel list phrasing, and consistent verb tenses (e.g., do not mix past and present tense in the same compound sentence). Report and fix errors without changing any fact.
- Plain-writing check (run on the `.tex` file being compiled; fix any HARD FAIL before reaching a gate, and report WARNINGs in the Review). Note: `--` / en-dash (U+2013) for date ranges is allowed.
  ```powershell
  $lines = Get-Content ".\<file>.tex" | Where-Object { $_ -notmatch '^\s*%' }
  $em = $lines | Select-String -Pattern ([string][char]0x2014 + '|(?<!-)---(?!-)')
  $bad = $lines | Select-String -Pattern '\b(leveraged|utilized|spearheaded|streamlined|orchestrated|robust|seamless|scalable|cutting-edge|comprehensive|dynamic|passionate|results-driven|proven track record|strong foundation|ensuring|enhancing|fostering|driving|strengthening)\b'
  $placeholders = $lines | Select-String -Pattern '\[X\]|Lorem ipsum'
  $handsOn = ($lines | Select-String -Pattern '\bhands-on\b' -AllMatches).Matches.Count
  $structured = ($lines | Select-String -Pattern '\bstructured\b' -AllMatches).Matches.Count
  $tails = $lines | Select-String -Pattern ',\s*(ensuring|enhancing|fostering|driving|strengthening|enabling|supporting)\b|\bto improve\b'
  Write-Host "HARD_FAIL emdash=$($em.Count) banned=$($bad.Count) placeholders=$($placeholders.Count)"
  Write-Host "WARNING hands-on=$handsOn structured=$structured tails=$($tails.Count)"
  if ($em) { $em }
  if ($bad) { $bad }
  if ($placeholders) { $placeholders }
  if ($tails) { $tails }
  ```
  - If a HARD FAIL comes from existing text on `<base-branch>` (not newly introduced): if it is only filler or a banned word, remove/rewrite it without changing any fact and flag the diff to the user; ask before editing only if removing it would change a fact or metric.
  - For the CV, also verify `hands-on` does not appear in the Summary section (at most 1 occurrence elsewhere in the file).

Cover letter only:
- Exactly one page: `pdfinfo <cover_letter>.pdf | Select-String Pages`.
- No "Lorem ipsum" and no `[ADD` left in the `.tex` or the extracted PDF text. If `[ADD` remains, do not reach Gate 2: ask the user for the missing fact.
- **Field checklist (required vs. optional):**
  - *Required (must be present):* Sender full name, sender email and phone (copied from the CV, appearing once at the top only), fixed **Date** in `DDth Month YYYY` ordinal format (never `\today`), bold **Subject** line (`Application for <Role>`), **Salutation** (`Dear <Name>,` or `Dear <Company> Hiring Team,`), **Body** (every sentence naming the concrete action taken and traced to the approved CV), and **Signature** (`Sincerely,` + plain-weight name only).
  - *Optional (omit and continue if not available; never invent or block with `[ADD`):* sender postal street address (`City, Country` is enough), sender LinkedIn/GitHub URLs, the separate **Recipient block** above Subject (include only when a personal name, department, or street address is known; otherwise omit it and use `Dear <Company> Hiring Team,`), and job reference number in the Subject line.
- The first sentence names the company and the role.
- Contact details appear once in the header; the signature is the name only.
