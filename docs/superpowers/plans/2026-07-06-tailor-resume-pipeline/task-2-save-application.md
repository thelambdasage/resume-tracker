# Task 2: `scripts/save_application.py`

Part of: [Tailor-Resume Pipeline Implementation Plan](../2026-07-06-tailor-resume-pipeline.md)

**Goal of this task:** a standalone CLI script that takes a company name plus paths to five already-generated content files, copies them into the `artifacts/tailored/<slug>/` convention, writes a `meta.json`, optionally commits, and prints a JSON manifest of what it wrote.

## Files

- Create: `scripts/save_application.py`
- Create: `artifacts/tailored/README.md`

## Interfaces

- Consumes: nothing from Task 1 directly - this script only deals with already-fetched/already-generated content on disk. Task 3 supplies the `--source-type`/`--source` values by reusing the `source_type`/`source` fields from Task 1's `fetch_jd.py` JSON output.
- Produces:
  - A pure function `slugify(company: str) -> str` - lowercase, non-alphanumeric runs collapsed to a single `-`, leading/trailing `-` stripped.
  - A pure-ish function `save_application(company, jd_content_file, analysis_content_file, resume_md, resume_tex, resume_pdf, source_type, source, repo_root, commit=False) -> dict` - does the file copying, `meta.json` writing, and optional git commit; returns a dict mapping each written filename to its absolute path (keys: `job_description.md`, `analysis.md`, `<slug>_Resume.md`, `<slug>_Resume.tex`, `<slug>_Resume.pdf`, `meta.json`).
  - A CLI: `python3 scripts/save_application.py --company "<Name>" --jd-content-file PATH --analysis-content-file PATH --resume-md PATH --resume-tex PATH --resume-pdf PATH --source-type {file,url,text} --source STR [--commit] [--repo-root PATH]`. Prints the same dict as JSON to stdout on success. `--repo-root` defaults to the current working directory. Task 3 invokes this with `--repo-root` set to the repo root and `--commit` set.

## Steps

- [ ] **Step 1: Write `scripts/save_application.py`**

  ```python
  #!/usr/bin/env python3
  """Save a tailored resume application into artifacts/tailored/<slug>/.

  Copies the JD snapshot, analysis notes, and tailored resume (.md/.tex/.pdf)
  into the repo's tailored-application convention, writes meta.json, and
  optionally creates one git commit for the application.
  """
  import argparse
  import json
  import re
  import shutil
  import subprocess
  import sys
  from datetime import datetime, timezone
  from pathlib import Path


  def slugify(company):
      slug = company.lower()
      slug = re.sub(r"[^a-z0-9]+", "-", slug)
      slug = slug.strip("-")
      return slug


  def save_application(
      company,
      jd_content_file,
      analysis_content_file,
      resume_md,
      resume_tex,
      resume_pdf,
      source_type,
      source,
      repo_root,
      commit=False,
  ):
      slug = slugify(company)
      target = Path(repo_root) / "artifacts" / "tailored" / slug
      target.mkdir(parents=True, exist_ok=True)

      file_map = {
          "job_description.md": jd_content_file,
          "analysis.md": analysis_content_file,
          f"{slug}_Resume.md": resume_md,
          f"{slug}_Resume.tex": resume_tex,
          f"{slug}_Resume.pdf": resume_pdf,
      }
      written = {}
      for dest_name, src_path in file_map.items():
          dest_path = target / dest_name
          shutil.copyfile(src_path, dest_path)
          written[dest_name] = str(dest_path)

      meta = {
          "company": company,
          "slug": slug,
          "generated_at": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
          "jd_source_type": source_type,
          "jd_source": source,
      }
      meta_path = target / "meta.json"
      meta_path.write_text(json.dumps(meta, indent=2) + "\n", encoding="utf-8")
      written["meta.json"] = str(meta_path)

      if commit:
          subprocess.run(["git", "add", str(target)], cwd=repo_root, check=True)
          subprocess.run(
              ["git", "commit", "-m", f"Tailor resume for {company}"],
              cwd=repo_root,
              check=True,
          )

      return written


  def main():
      parser = argparse.ArgumentParser(
          description="Save a tailored resume application under artifacts/tailored/<slug>/."
      )
      parser.add_argument("--company", required=True)
      parser.add_argument("--jd-content-file", required=True)
      parser.add_argument("--analysis-content-file", required=True)
      parser.add_argument("--resume-md", required=True)
      parser.add_argument("--resume-tex", required=True)
      parser.add_argument("--resume-pdf", required=True)
      parser.add_argument("--source-type", required=True, choices=["file", "url", "text"])
      parser.add_argument("--source", required=True)
      parser.add_argument("--commit", action="store_true")
      parser.add_argument(
          "--repo-root", default=".", help="Path to repo root (defaults to current directory)"
      )
      args = parser.parse_args()

      repo_root = Path(args.repo_root).resolve()

      try:
          written = save_application(
              company=args.company,
              jd_content_file=args.jd_content_file,
              analysis_content_file=args.analysis_content_file,
              resume_md=args.resume_md,
              resume_tex=args.resume_tex,
              resume_pdf=args.resume_pdf,
              source_type=args.source_type,
              source=args.source,
              repo_root=repo_root,
              commit=args.commit,
          )
      except FileNotFoundError as e:
          print(f"error: input file not found: {e.filename}", file=sys.stderr)
          sys.exit(1)
      except subprocess.CalledProcessError as e:
          print(f"error: git command failed: {e}", file=sys.stderr)
          sys.exit(1)

      print(json.dumps(written, indent=2))


  if __name__ == "__main__":
      main()
  ```

- [ ] **Step 2: Make it executable**

  Run: `chmod +x scripts/save_application.py`

- [ ] **Step 3: Write `artifacts/tailored/README.md`**

  ```markdown
  # Tailored applications

  Each subdirectory here is one company's tailored application, named by slug (lowercase, non-alphanumeric runs collapsed to a single hyphen).
  Directories are created and updated by `scripts/save_application.py`, invoked through the `/tailor-resume` skill - do not hand-edit files here except to fix a genuine content error.

  Each `<slug>/` directory contains:

  - `job_description.md` - a snapshot of the job description text at the time this application was tailored.
  - `analysis.md` - notes on how the JD was matched against the master resume (keywords, emphasis choices, gaps).
  - `<slug>_Resume.md` - the tailored resume content, markdown-only (no LaTeX boilerplate).
  - `<slug>_Resume.tex` - the tailored resume LaTeX source, generated from `<slug>_Resume.md` using `artifacts/master/ArnabDey_Resume_Master.tex` as the template.
  - `<slug>_Resume.pdf` - the compiled, one-page-verified resume PDF.
  - `meta.json` - `{company, slug, generated_at, jd_source_type, jd_source}`.

  Re-tailoring for the same company overwrites this directory in place.
  Git history is the version log - if you need to see how a tailored resume evolved, use `git log -p` on that directory rather than looking for parallel timestamped copies.

  If the master resume (`artifacts/master/`) changes after a company's application was tailored, that company's files here are **not** automatically updated - re-run `/tailor-resume` for that company if you want it refreshed.
  ```

- [ ] **Step 4: Manually verify `slugify` behavior**

  Run:
  ```bash
  python3 -c "
  import sys; sys.path.insert(0, 'scripts')
  from save_application import slugify
  print(slugify('Acme Corp'))
  print(slugify('Acme Corp.'))
  print(slugify('Acme   &  Co.!!'))
  "
  ```
  Expected output, three lines:
  ```
  acme-corp
  acme-corp
  acme-co
  ```

- [ ] **Step 5: Manually verify a fresh save (no commit)**

  Run:
  ```bash
  mkdir -p /tmp/save_app_test
  echo "# JD" > /tmp/save_app_test/jd.md
  echo "# Analysis" > /tmp/save_app_test/analysis.md
  echo "# Resume" > /tmp/save_app_test/resume.md
  echo '\documentclass{article}' > /tmp/save_app_test/resume.tex
  printf '%%PDF-1.4 fake' > /tmp/save_app_test/resume.pdf

  python3 scripts/save_application.py \
    --company "Acme Corp" \
    --jd-content-file /tmp/save_app_test/jd.md \
    --analysis-content-file /tmp/save_app_test/analysis.md \
    --resume-md /tmp/save_app_test/resume.md \
    --resume-tex /tmp/save_app_test/resume.tex \
    --resume-pdf /tmp/save_app_test/resume.pdf \
    --source-type text --source inline \
    --repo-root "$(pwd)"

  ls artifacts/tailored/acme-corp/
  cat artifacts/tailored/acme-corp/meta.json
  ```
  Expected: JSON manifest printed to stdout with 6 keys; `ls` shows `job_description.md analysis.md acme-corp_Resume.md acme-corp_Resume.tex acme-corp_Resume.pdf meta.json`; `meta.json` shows `"company": "Acme Corp"`, `"slug": "acme-corp"`, `"jd_source_type": "text"`, `"jd_source": "inline"`.

- [ ] **Step 6: Manually verify overwrite-on-rerun**

  Run:
  ```bash
  echo "# JD v2" > /tmp/save_app_test/jd.md
  python3 scripts/save_application.py \
    --company "Acme Corp" \
    --jd-content-file /tmp/save_app_test/jd.md \
    --analysis-content-file /tmp/save_app_test/analysis.md \
    --resume-md /tmp/save_app_test/resume.md \
    --resume-tex /tmp/save_app_test/resume.tex \
    --resume-pdf /tmp/save_app_test/resume.pdf \
    --source-type text --source inline \
    --repo-root "$(pwd)"

  cat artifacts/tailored/acme-corp/job_description.md
  ls artifacts/tailored/ | wc -l
  ```
  Expected: `job_description.md` now reads `# JD v2`; `artifacts/tailored/` still has exactly one directory (`acme-corp`), confirming overwrite-in-place rather than a duplicate.

  Clean up the test artifact once verified: `rm -rf artifacts/tailored/acme-corp /tmp/save_app_test`

- [ ] **Step 7: Manually verify `--commit` behavior in a scratch repo**

  Run (uses a throwaway repo so this does not create a real commit in resume-tracker):
  ```bash
  rm -rf /tmp/save_app_git_test && mkdir -p /tmp/save_app_git_test/artifacts
  cd /tmp/save_app_git_test && git init -q && git config user.email "test@example.com" && git config user.name "Test" && cd -

  python3 scripts/save_application.py \
    --company "Beta Inc" \
    --jd-content-file /tmp/save_app_test/jd.md 2>/dev/null || true
  ```
  Since the scratch dir has no source files, instead run the full command with real source files:
  ```bash
  mkdir -p /tmp/save_app_test
  echo "# JD" > /tmp/save_app_test/jd.md
  echo "# Analysis" > /tmp/save_app_test/analysis.md
  echo "# Resume" > /tmp/save_app_test/resume.md
  echo '\documentclass{article}' > /tmp/save_app_test/resume.tex
  printf '%%PDF-1.4 fake' > /tmp/save_app_test/resume.pdf

  python3 scripts/save_application.py \
    --company "Beta Inc" \
    --jd-content-file /tmp/save_app_test/jd.md \
    --analysis-content-file /tmp/save_app_test/analysis.md \
    --resume-md /tmp/save_app_test/resume.md \
    --resume-tex /tmp/save_app_test/resume.tex \
    --resume-pdf /tmp/save_app_test/resume.pdf \
    --source-type text --source inline \
    --commit \
    --repo-root /tmp/save_app_git_test

  git -C /tmp/save_app_git_test log --oneline
  ```
  Expected: `git log --oneline` shows one commit with message `Tailor resume for Beta Inc`.

  Clean up: `rm -rf /tmp/save_app_git_test /tmp/save_app_test`

- [ ] **Step 8: Commit**

  ```bash
  git add scripts/save_application.py artifacts/tailored/README.md
  git commit -m "Add save_application.py output adapter and tailored/ README"
  ```
