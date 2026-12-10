# Task 3: `.claude/skills/tailor-resume/SKILL.md`

Part of: [Tailor-Resume Pipeline Implementation Plan](../2026-07-06-tailor-resume-pipeline.md)

**Goal of this task:** the orchestration skill invoked as `/tailor-resume <company name> <jd source>` that ties Task 1's `fetch_jd.py` and Task 2's `save_application.py` together with the LLM's own resume-tailoring reasoning, producing one committed tailored application per invocation.

This is a Markdown instructions file consumed by Claude Code's skill system, not a Python module - there is no automated test for it. Its correctness is verified by Task 5's full end-to-end run.

## Files

- Create: `.claude/skills/tailor-resume/SKILL.md`

## Interfaces

- Consumes:
  - `scripts/fetch_jd.py` (Task 1): CLI `python3 scripts/fetch_jd.py (--file PATH | --url URL | --text TEXT)` → JSON on stdout `{"text", "source_type", "source", "fetched_at"}`; non-zero exit + stderr message on failure.
  - `scripts/save_application.py` (Task 2): CLI `python3 scripts/save_application.py --company NAME --jd-content-file PATH --analysis-content-file PATH --resume-md PATH --resume-tex PATH --resume-pdf PATH --source-type {file,url,text} --source STR --commit --repo-root PATH` → JSON manifest on stdout.
  - `artifacts/master/ArnabDey_Resume_Master.md` and `artifacts/master/ArnabDey_Resume_Master.tex` (already exist).
  - `~/.claude/skills/latex-document-skill/scripts/compile_latex.sh` (already installed) for LaTeX compilation.
  - Reasoning logic from the already-installed `job-description-analyzer`, `resume-tailor`, and `resume-bullet-writer` skills (no code interface - the orchestrating skill invokes them as sub-skills / applies their guidance directly).
- Produces: one committed directory `artifacts/tailored/<slug>/` per invocation (via Task 2's script), and a chat-visible summary of what was produced.

## Steps

- [ ] **Step 1: Create the skill directory**

  Run: `mkdir -p .claude/skills/tailor-resume`

- [ ] **Step 2: Write `.claude/skills/tailor-resume/SKILL.md`**

  ```markdown
  ---
  name: tailor-resume
  description: Generate a tailored, one-page, ATS-friendly resume for a specific company and job posting, starting from the master resume and a job description (file, URL, or literal text). Invoke as /tailor-resume <company name> <jd source>.
  ---

  # Tailor Resume

  Produces one committed application under `artifacts/tailored/<slug>/`: a JD snapshot, analysis notes, and a tailored one-page resume (`.md` + `.tex` + `.pdf`), derived from the master resume without fabricating any content.

  ## Invocation

  `/tailor-resume <company name> <jd source>`

  - `<company name>` is a free-text company name, e.g. `Acme Corp`. Quote it if it contains spaces.
  - `<jd source>` is one of:
    - a path to an existing file on disk → treat as a **file** source
    - a string starting with `http://` or `https://` → treat as a **url** source
    - anything else → treat as **literal text**, joining all remaining arguments as-is

  If `<jd source>` is ambiguous (e.g. it looks like a file path but the file doesn't exist), fail loudly and ask the user to clarify rather than silently falling back to literal text.

  ## Orchestration steps

  1. **Parse arguments.** Split the invocation into `<company name>` and `<jd source>` per the rules above. Determine `source_type` (`file` | `url` | `text`) and the exact `source` value to pass through.

  2. **Fetch the job description.** Run:
     ```bash
     python3 scripts/fetch_jd.py --file "<path>"     # if source_type == file
     python3 scripts/fetch_jd.py --url "<url>"       # if source_type == url
     python3 scripts/fetch_jd.py --text "<text>"      # if source_type == text
     ```
     Parse the JSON on stdout: `{"text", "source_type", "source", "fetched_at"}`. If the command exits non-zero, stop and surface the stderr message to the user verbatim - do not retry with a different source type on your own initiative.

  3. **Compose `job_description.md`.** Write the fetched `text` to a scratch file as a JD snapshot, with a one-line header:
     ```markdown
     # Job Description - <company name>

     Fetched: <fetched_at> | Source: <source_type> (<source>)

     <text, verbatim>
     ```

  4. **Analyze the job description.** Apply the `job-description-analyzer` skill's method to `job_description.md`: extract required/preferred skills, seniority signals, keywords likely used by an ATS, and the 3-5 highest-leverage themes to emphasize. Write the result to a scratch file `analysis.md` as prose/bullet notes - this becomes the permanent record of *why* the tailored resume looks the way it does.

  5. **Tailor the resume content.** Read `artifacts/master/ArnabDey_Resume_Master.md`. Apply the `resume-tailor` and `resume-bullet-writer` skills' guidance together with `analysis.md` to:
     - reorder/re-emphasize bullets that match the JD's highest-leverage themes
     - rephrase bullets using the JD's terminology where it's a true match (e.g. if the JD says "distributed systems" and a bullet already describes distributed work, use that phrase)
     - never invent a metric, technology, or responsibility that isn't in the master resume - the master resume and the real JD text are the only two sources of truth; when in doubt, prefer the master resume's exact wording
     Write the tailored content to a scratch file `<slug>_Resume.md`, same structure/sections as the master `.md`.

  6. **Generate the tailored `.tex`.** Using `artifacts/master/ArnabDey_Resume_Master.tex` as the structural template (same preamble, same custom commands, same one-page tuning), substitute in the content from `<slug>_Resume.md`. Write to a scratch file `<slug>_Resume.tex`.

  7. **Compile.** Run:
     ```bash
     bash ~/.claude/skills/latex-document-skill/scripts/compile_latex.sh <slug>_Resume.tex
     ```

  8. **Verify one page.** Run:
     ```bash
     pdfinfo <slug>_Resume.pdf | grep Pages
     ```
     If it does not print `Pages: 1`, trim the `.tex` content (tighten `\vspace` values, merge or shorten bullets - never truncate mid-sentence) and re-run steps 7-8 until it does. Never proceed to step 9 with anything other than a verified 1-page PDF.

  9. **Save and commit.** Ensure the four scratch files (`job_description.md`, `analysis.md`, `<slug>_Resume.md`, `<slug>_Resume.tex`) plus the compiled `<slug>_Resume.pdf` all exist, then run:
     ```bash
     python3 scripts/save_application.py \
       --company "<company name>" \
       --jd-content-file <scratch path>/job_description.md \
       --analysis-content-file <scratch path>/analysis.md \
       --resume-md <scratch path>/<slug>_Resume.md \
       --resume-tex <scratch path>/<slug>_Resume.tex \
       --resume-pdf <scratch path>/<slug>_Resume.pdf \
       --source-type <source_type> \
       --source "<source>" \
       --commit \
       --repo-root <repo root>
     ```
     Use the JSON manifest on stdout to confirm all six files were written.

  10. **Report to the user.** Summarize: the company slug used, the directory the application was saved to, the git commit created, the JD source used, and 2-3 sentences on what was emphasized/changed relative to the master resume and why (drawing from `analysis.md`). Explicitly note if any content had to be trimmed to fit one page.

  ## Hard rules

  - No fabrication: every bullet in the tailored resume must be traceable to the master resume's existing content. Rephrasing and re-ordering for JD-fit is expected and encouraged; inventing new facts is not.
  - One page max: never save a PDF that isn't verified as exactly one page.
  - Author `.tex` before `.pdf`: never hand-edit or reverse-engineer a PDF.
  - If `fetch_jd.py` fails (bad URL, missing file), stop and report the exact error - do not paper over it with placeholder JD text.
  ```

- [ ] **Step 3: Manually verify the skill file is well-formed**

  Run: `head -5 .claude/skills/tailor-resume/SKILL.md`
  Expected: valid YAML frontmatter block (`---` / `name:` / `description:` / `---`) followed by the `# Tailor Resume` heading, matching the format used by this environment's other skills (e.g. `~/.claude/skills/resume-tailor/SKILL.md`).

  Run: `grep -n "scripts/fetch_jd.py\|scripts/save_application.py\|latex-document-skill/scripts/compile_latex.sh\|artifacts/master/ArnabDey_Resume_Master" .claude/skills/tailor-resume/SKILL.md`
  Expected: all four paths are found, confirming the skill references Task 1's script, Task 2's script, the already-installed LaTeX compiler, and the actual master resume files by their real paths (no typos, no stale filenames).

- [ ] **Step 4: Commit**

  ```bash
  git add .claude/skills/tailor-resume/SKILL.md
  git commit -m "Add tailor-resume orchestration skill"
  ```
