# Tailor-Resume Pipeline — Design Spec

Date: 2026-07-06
Status: Approved for planning

## 1. Goal

Take the master resume (`artifacts/master/ArnabDey_Resume_Master.md` / `.tex`) plus a job description, and produce a tailored, ATS-friendly, one-page resume for that specific company — with full transparency (what JD it was tailored against, why, and a git commit recording it).

Invocation is a project-scoped slash command: `/tailor-resume`.

## 2. Non-goals (explicitly out of scope for this spec)

- Chrome extension for capturing job postings in-browser. Mentioned by the user as a future direction; this spec only ensures the architecture doesn't block it later (see Section 8).
- Async storage of tailored PDFs to a database. Same treatment — future extension point, not built now.
- A full application-tracking system (status: applied / interview / offer / rejected). Out of scope; may be a separate future spec.
- Automated test suite / CI. Two small scripts get manual verification (Section 7); formal pytest suite is not justified at this size (YAGNI).

## 3. Design Principles

- **KISS**: tailoring itself (judging JD fit, rewriting bullet emphasis) is an LLM reasoning task and stays as skill instructions, not code. Only mechanical I/O (fetching JD text, filing outputs into the repo, git commit) is scripted.
- **DRY**: slug computation and file-placement conventions live in exactly one place (`scripts/save_application.py`) so every tailoring run — now or from a future Chrome extension — produces identically-shaped output.
- **Open/Closed**: JD input and output storage are each behind one narrow seam (a script contract), so a new JD source (browser extension payload) or a new output sink (database) can be added by writing a new implementation behind the same contract, without touching the tailoring skill logic.
- **No fabrication**: tailoring may reorder, reword, emphasize, or de-emphasize bullets/skills already present in the master resume. It must never invent employers, numbers, or claims not present in the master. This is a hard constraint, not a style preference (established during master-resume work this session).

## 4. Architecture Overview

```
JD source (file | URL | pasted text)
      │
      ▼
scripts/fetch_jd.py            [input adapter — deterministic, scripted]
      │  JSON: {text, source_type, source, fetched_at}
      ▼
.claude/skills/tailor-resume/SKILL.md   [orchestration — LLM-driven]
      │  - reads artifacts/master/ArnabDey_Resume_Master.md
      │  - applies job-description-analyzer skill logic → analysis.md content
      │  - applies resume-tailor + resume-bullet-writer skill logic → tailored resume.md
      │  - converts tailored resume.md into tailored resume.tex (master .tex structure + swapped bullets)
      │  - compiles PDF via existing scripts/compile_latex.sh (from latex-document-skill), verifies 1 page
      │  - writes the 3 authored files (job_description.md, analysis.md, resume.md) + .tex + .pdf to a scratch dir
      ▼
scripts/save_application.py    [output sink — deterministic, scripted]
      │  - slugifies company name
      │  - places files at artifacts/tailored/<slug>/ with canonical names
      │  - writes meta.json manifest
      │  - git add + commit (one commit per tailoring run)
      ▼
artifacts/tailored/<slug>/
```

## 5. Components

### 5.1 `scripts/fetch_jd.py` (input adapter)

CLI contract (exactly one of the three required, argparse mutually-exclusive group):

```
python3 scripts/fetch_jd.py --file <path>
python3 scripts/fetch_jd.py --url <url>
python3 scripts/fetch_jd.py --text "<literal JD text>"
```

Behavior:
- `--file`: read the file as plain text (assumes the user already pasted/saved the JD as text/markdown).
- `--url`: HTTP GET via `requests` (reasonable timeout, e.g. 15s), extract visible text via `BeautifulSoup(...).get_text()`, collapse excess whitespace. On non-200 status, timeout, or empty extracted text, exit non-zero with a clear stderr message (e.g. "could not extract JD text from URL — paste it as --text instead").
- `--text`: use the literal argument as-is.

Output: on success, a single JSON object on stdout:

```json
{
  "text": "...",
  "source_type": "file" | "url" | "text",
  "source": "<path, url, or 'inline'>",
  "fetched_at": "2026-07-06T12:34:56Z"
}
```

Exit code 0 on success, non-zero on failure (with a human-readable message on stderr — no stack traces).

Dependencies: `requests`, `beautifulsoup4` — declared in `scripts/requirements.txt` (separate from the latex-document-skill's own `requirements.txt`).

### 5.2 `.claude/skills/tailor-resume/SKILL.md` (orchestration, project-scoped)

Invoked as `/tailor-resume <company name> <jd source>`, where `<jd source>` is free-form (a file path, a URL, or pasted text) — the skill itself (LLM judgment) decides which explicit flag to call `fetch_jd.py` with, keeping the script's own contract simple and unambiguous.

Steps the skill instructions must specify:

1. Parse `<company name>` and `<jd source>` from the invocation.
2. Call `scripts/fetch_jd.py` with the appropriate flag; parse the returned JSON.
3. Compose `job_description.md`: a short metadata header (source type, source, fetched-at) followed by the JD text verbatim.
4. Run the job-description-analyzer skill's approach against the JD + master resume to produce `analysis.md`: match score/summary, key requirements, keyword list, gaps. This is authored content (LLM), not a template fill.
5. Run the resume-tailor + resume-bullet-writer skills' approach: starting from `artifacts/master/ArnabDey_Resume_Master.md`, reorder/reword bullets and the skills list to foreground what the JD asks for. Enforce the no-fabrication rule (Section 3). Produce tailored `<Company>_Resume.md`.
6. Convert the tailored `.md` into a tailored `.tex`, using `artifacts/master/ArnabDey_Resume_Master.tex` as the structural template (same custom commands/preamble) with bullet content swapped in.
7. Compile via `bash ~/.claude/skills/latex-document-skill/scripts/compile_latex.sh` (same tool used for the master resume). Verify via `pdfinfo` that the result is exactly 1 page; if not, trim content (same tightening process used for the master resume) and recompile.
8. Write all 5 files (`job_description.md`, `analysis.md`, `<Company>_Resume.md`, `.tex`, `.pdf`) to a scratch directory (the session scratchpad, not the repo).
9. Call `scripts/save_application.py` (Section 5.3) pointing at the scratch files, with `--commit`.
10. Report to the user: final directory path, match score summary, and confirmation of the git commit.

### 5.3 `scripts/save_application.py` (output sink)

CLI contract:

```
python3 scripts/save_application.py \
  --company "Acme Corp" \
  --jd-content-file <path> \
  --analysis-content-file <path> \
  --resume-md <path> \
  --resume-tex <path> \
  --resume-pdf <path> \
  --source-type <file|url|text> \
  --source <original source string> \
  [--commit]
```

Behavior:
1. Compute `slug` from `--company`: lowercase, replace runs of non `[a-z0-9]` characters with a single `-`, strip leading/trailing `-`.
2. Target directory: `artifacts/tailored/<slug>/`. Created if absent; if present (re-tailoring the same company), files are overwritten in place — git history is the version log for re-tailors, so no separate versioning scheme is needed.
3. Copy the provided files into the target directory with canonical names:
   - `job_description.md`
   - `analysis.md`
   - `<slug>_Resume.md`
   - `<slug>_Resume.tex`
   - `<slug>_Resume.pdf`
4. Write `meta.json` in the target directory:
   ```json
   {
     "company": "Acme Corp",
     "slug": "acme-corp",
     "generated_at": "2026-07-06T12:34:56Z",
     "jd_source_type": "url",
     "jd_source": "https://..."
   }
   ```
   This file is deliberately DB-row-shaped — it's the natural payload for a future database-backed output sink (Section 8).
5. If `--commit`: `git add artifacts/tailored/<slug>/` then `git commit -m "Tailor resume for <Company>"` (run with cwd at repo root).
6. Print a JSON manifest of absolute paths written, to stdout.

No external dependencies beyond the Python standard library.

## 6. Directory & Naming Conventions

```
artifacts/
  master/
    ArnabDey_Resume_Master.md
    ArnabDey_Resume_Master.tex
    ArnabDey_Resume_Master.pdf
  tailored/
    <slug>/
      job_description.md
      analysis.md
      <slug>_Resume.md
      <slug>_Resume.tex
      <slug>_Resume.pdf
      meta.json
```

Slug rule: lowercase, non-alphanumeric runs → single hyphen, no leading/trailing hyphen (e.g. "Acme Corp." → `acme-corp`).

## 7. Error Handling & Edge Cases

- **URL fetch fails** (timeout, non-200, JS-rendered page with no static text): `fetch_jd.py` exits non-zero with a clear message; skill tells the user to paste the JD as text instead. No silent fallback to empty text.
- **Tailored PDF exceeds 1 page**: skill must trim (tighter bullets, merge related bullets) and recompile before saving — same process already used for the master resume. Never save a >1-page tailored resume.
- **Re-tailoring the same company**: overwrites `artifacts/tailored/<slug>/` in place; the git commit for that run shows the diff against the previous tailoring. This is intentional — one canonical tailored resume per company, history via git.
- **Master resume changes after a tailored version exists**: tailored versions are point-in-time snapshots and are NOT auto-updated when the master changes. Re-run `/tailor-resume` for that company if you want it refreshed against the new master.
- **No fabrication**: enforced as a hard rule in the skill instructions (Section 3), not just a style guideline.

## 8. Future Extension Points (documented now, not built)

- **New JD source** (e.g. a Chrome extension sending the currently-viewed job posting): add a new branch to `fetch_jd.py`'s contract (e.g. `--payload <json>`) or a sibling script with the same JSON output shape. The orchestration skill and everything downstream is unaffected.
- **New output sink** (e.g. async write to a database instead of/in addition to local files): `meta.json`'s shape is already the natural row schema. Implement a `save_application_db.py` (or extend `save_application.py` with a `--sink db` flag) that accepts the same 5 content files + metadata and writes to the DB instead of the filesystem. The orchestration skill calls the same conceptual step ("persist the application") regardless of which sink is behind it.
- **Application tracking** (status per company: applied/interview/offer): a natural follow-on that would read `meta.json` files across `artifacts/tailored/*/` as its data source — deferred to its own spec.

## 9. Testing Strategy

Given the small size of the two scripts, formal automated tests are not justified yet (YAGNI/KISS). Verification is manual, done once during implementation (Section 10, task T7):
- `fetch_jd.py` exercised once each for `--file`, `--url`, `--text`.
- `save_application.py` exercised once for a fresh company (creates dir) and once for a re-run of the same company (overwrites, single dir).
- One full end-to-end `/tailor-resume` run against a real or representative job description, checking: 1-page PDF, correct directory/file layout, `meta.json` contents, and a git commit created.

## 10. Atomic Task Breakdown (for implementation planning)

- **T1**: Create `scripts/requirements.txt` with `requests`, `beautifulsoup4`.
- **T2**: Implement `scripts/fetch_jd.py` per Section 5.1 contract.
- **T3**: Implement `scripts/save_application.py` per Section 5.3 contract (slugify, file placement, `meta.json`, git commit).
- **T4**: Create `artifacts/tailored/` directory in the repo (with a short `README.md` documenting the convention from Section 6, so it isn't tribal knowledge).
- **T5**: Write `.claude/skills/tailor-resume/SKILL.md` implementing the orchestration steps in Section 5.2.
- **T6**: Update repo `CLAUDE.md` to document the pipeline (directory layout, how to invoke `/tailor-resume`, the no-fabrication rule).
- **T7**: Manual end-to-end verification per Section 9 (all sub-checks).
- **T8**: (Not built now — tracked here only so it isn't lost) Future spec for application-status tracking, once enough tailored applications exist to need it.
