# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a personal resume-tracking workspace for Arnab Dey, not a software project. It has no build system, package manager, or test suite.
It is the single source of truth for Arnab's resumes; `~/Documents/Personal/industry/SDE Roles/` is a read-only archive.

- `artifacts/master/ArnabDey_Resume_Master.md` - the fact library: every true bullet, metric and skill. Longer than one page on purpose. Edit facts here first.
- `artifacts/master/ArnabDey_Resume_Master.tex` / `.pdf` - the comprehensive master resume built from the library (may exceed one page), using a "Jake's Resume" style template (`\resumeItem`, `\resumeSubheading`, `\highlight`, `\resumeSubHeadingListStart/End`).
- `artifacts/tailored/<Company>/` - one folder per application: `ArnabDey_SWE-L2_<Company>_<YYYY-MM-DD>.{tex,md,pdf}`, cover letters as `ArnabDey_CoverLetter_<Company>_<YYYY-MM-DD>.{tex,pdf}`, plus `analysis.md`, `job_description.md` and `meta.json` (with the LifeOS `job_id` when it came from the jobs picker).
- `.claude/skills/tailor-resume/SKILL.md` - the tailoring procedure. LifeOS `scripts/skills/tailor.sh` runs it for each surfaced job and never commits; review and commit new folders by hand.

The repository is expected to grow into a place for tailoring resumes/cover letters to specific job applications, tracking application status, and related career-search artifacts (see the resume/career skills available in this environment: `resume-tailor`, `resume-ats-optimizer`, `cover-letter-generator`, `job-description-analyzer`, `resume-bullet-writer`, `resume-quantifier`, `resume-version-manager`, `resume-formatter`, etc.). When a task matches one of these skills, use it rather than editing LaTeX by hand.

## Working with the LaTeX resume

To compile the master to PDF:

```bash
cd artifacts/master
pdflatex ArnabDey_Resume_Master.tex
```

Run `pdflatex` twice if cross-references or the table of contents look stale (not currently used in this file, but standard practice). Clean up LaTeX auxiliary files (`.aux`, `.log`, `.out`) after compiling if they aren't meant to be committed.

Notes specific to this file's structure:

- `\pdfgentounicode=1` plus `\input{glyphtounicode}` are set for ATS (resume-parsing) compatibility - preserve these if restructuring the preamble.
- Section content uses the `\resumeItem` / `\resumeSubheading` custom commands defined near the top of the file rather than plain LaTeX lists - follow the existing pattern when adding bullets or new roles instead of introducing new formatting commands.
- Inline `% PLACEHOLDER:` comments mark bullets awaiting real data (e.g., exact latency SLAs, business-impact metrics). When filling these in, replace the placeholder comment and bullet together rather than leaving stale TODO text.

## Conventions

- The master may run past one page and keeps its Summary; every tailored resume must fit one page and never has a Summary section.
- Tailored resumes: this template's margins/spacing (`\addtolength{...}`, `\vspace{-Npt}` tweaks) are tuned for that constraint. Adding content usually requires trimming elsewhere rather than letting it overflow to a second page.
- Bullets favor quantified, outcome-oriented phrasing (scale, percentages, team size, adoption numbers) over duty descriptions - match this voice when editing or adding experience bullets.
