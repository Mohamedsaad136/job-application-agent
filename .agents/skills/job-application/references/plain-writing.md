# Plain Writing Rules (CV and Cover Letter)

Read this before editing the CV `.tex` file (Step 1) and before writing the cover letter `.tex` file (Step 3).

## Goal

Write concrete, plain English that names what was built, used, or fixed. Avoid empty buzzwords and sentences that could be pasted into any other candidate's CV.

## Core rules

1. **Bullet shape:** `Action verb + tool/artifact + what it did`.
   - If there is no real metric, do **not** invent one. Say what was built, configured, or fixed instead.
   - Example: "Built a REST API in Python with FastAPI and PostgreSQL to manage user permissions and audit logs."
2. **Simple verbs:** Prefer `built`, `wrote`, `ran`, `fixed`, `automated`, `configured`, `set up`, `tested`, `debugged`, `simulated`.
   - Avoid inflated verbs: `leveraged`, `utilized`, `spearheaded`, `streamlined`, `orchestrated`.
3. **No trailing filler tails:** Do not end bullets or sentences with:
   - `to improve X and Y`
   - `, strengthening ...`
   - `, ensuring ...`
   - `, enhancing ...`
   - `, fostering ...`
   - `, driving ...`
4. **No triples of abstract nouns/adjectives:** Avoid chains like `reliability, availability, and security` or `scalable, robust, and seamless`. Listing three concrete tools (`Docker, Kubernetes, Helm`) is fine.
5. **No unsupported adjectives:** Only use `secure`, `highly available`, or similar when the next words show how (e.g., "in a private subnet with security groups").
6. **Vary sentence length:** Do not write every bullet with the exact same length and rhythm. Mix short bullets (8-12 words) with medium ones (15-22 words).
7. **Orphan test:** If a bullet could be moved to another candidate's CV with no change, either remove it or replace it with `[ADD: specific detail]` and ask the user.
8. **Repetition limits:** Keep `hands-on` and `structured` to at most **1 occurrence per file**, and do not use `hands-on` in the CV summary.
9. **No em dashes:** Never use `—` (U+2014) or `---` inside sentences. Date ranges use `--` (LaTeX en-dash), which is fine.

## Hard-fail banned words and phrases

Do not introduce these in the CV or cover letter (and flag them if already on the base branch):

- `leveraged`, `utilized`, `spearheaded`, `streamlined`, `orchestrated`
- `robust`, `seamless`, `scalable`, `cutting-edge`, `comprehensive`, `dynamic`
- `passionate`, `results-driven`, `proven track record`, `strong foundation`
- `ensuring`, `enhancing`, `fostering`, `driving`, `strengthening`
