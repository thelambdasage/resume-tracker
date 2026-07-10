# Task 5: End-to-end verification

Part of: [Tailor-Resume Pipeline Implementation Plan](../2026-07-06-tailor-resume-pipeline.md)

**Goal of this task:** prove the whole pipeline works together on a real job posting, exactly as spec §9 requires ("one full e2e `/tailor-resume` run"), and leave the repo in a clean state afterward (either keep the result as the user's first real tailored application, or remove the test artifact - this is a judgment call for whoever runs this task, see Step 5).

This task has no code to write - it is a manual verification checklist. Do not skip it; Tasks 1-4 each verify their own script/skill/doc in isolation, but only this task verifies they compose correctly end to end.

## Files

None created or modified by this task itself (aside from whatever `/tailor-resume` produces under `artifacts/tailored/`, and `CLAUDE.md`/git state as a byproduct of running the real pipeline).

## Interfaces

- Consumes: `scripts/fetch_jd.py` (Task 1), `scripts/save_application.py` (Task 2), `.claude/skills/tailor-resume/SKILL.md` (Task 3), and the updated `CLAUDE.md` (Task 4) - all must already exist and be committed.
- Produces: one real `artifacts/tailored/<slug>/` application directory and its commit, used as evidence the pipeline works. Whether this is kept as the user's actual first application or removed is decided in Step 5.

## Steps

- [ ] **Step 1: Confirm prerequisites are in place**

  Run: `git log --oneline -5`
  Expected: commits from Tasks 1-4 are all present (`Add fetch_jd.py JD input adapter`, `Add save_application.py output adapter and tailored/ README`, `Add tailor-resume orchestration skill`, `Update CLAUDE.md for the master resume and tailor-resume pipeline`).

  Run: `pdfinfo artifacts/master/ArnabDey_Resume_Master.pdf | grep Pages`
  Expected: `Pages: 1` (the master resume must itself be in a known-good state before tailoring from it).

- [ ] **Step 2: Pick a real job posting to test with**

  Use an actual job posting relevant to the user's search - either:
  - a URL to a live job posting page, or
  - the text of a real job description pasted as literal text, or
  - a job description saved to a file

  Ask the user which one they'd like to use for this first real run, and get the company name and JD source from them, rather than inventing a fictitious posting - this run doubles as the user's actual first tailored application if it goes well.

- [ ] **Step 3: Run the pipeline**

  Invoke: `/tailor-resume <company name> <jd source>`

  Watch it execute all 10 orchestration steps from `.claude/skills/tailor-resume/SKILL.md`: fetch → compose JD snapshot → analyze → tailor content → generate `.tex` → compile → verify one page → save + commit → report.

- [ ] **Step 4: Verify the output by hand**

  Run: `ls artifacts/tailored/<slug>/`
  Expected: exactly six files - `job_description.md`, `analysis.md`, `<slug>_Resume.md`, `<slug>_Resume.tex`, `<slug>_Resume.pdf`, `meta.json`.

  Run: `pdfinfo artifacts/tailored/<slug>/<slug>_Resume.pdf | grep Pages`
  Expected: `Pages: 1`.

  Run: `pdftoppm -png -r 150 artifacts/tailored/<slug>/<slug>_Resume.pdf /tmp/tailored_preview` then view `/tmp/tailored_preview-1.png`.
  Expected: visually clean one-page resume, no overflow, no obviously broken LaTeX (missing braces, stray placeholder text, mangled special characters).

  Read `artifacts/tailored/<slug>/<slug>_Resume.md` side by side with `artifacts/master/ArnabDey_Resume_Master.md`.
  Expected: every fact in the tailored version traces back to the master version or the fetched JD text - no invented metrics, technologies, or responsibilities. Differences should read as re-ordering, re-emphasis, or rephrasing toward the JD's language, not new content.

  Read `artifacts/tailored/<slug>/meta.json`.
  Expected: `company` matches what was passed in, `slug` is the correctly slugified form, `jd_source_type` and `jd_source` match what was actually used, `generated_at` is a plausible UTC timestamp.

  Run: `git log --oneline -1`
  Expected: top commit is `Tailor resume for <Company>`, and `git show --stat HEAD` shows exactly the six files under `artifacts/tailored/<slug>/` as added/changed (nothing unrelated swept in).

- [ ] **Step 5: Decide whether to keep this run's output**

  Ask the user: keep this as their real first tailored application (if the company/posting was genuine), or remove it as a test artifact.

  If removing:
  ```bash
  git revert --no-edit HEAD
  ```
  (use `git revert`, not `git reset --hard`, so the pipeline's own commit history stays intact for future reference)

  If keeping: no further action - Task 5 and the whole plan are complete.
