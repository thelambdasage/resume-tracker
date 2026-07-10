# Tailor-Resume Pipeline Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a `/tailor-resume <company> <jd-source>` pipeline that takes the master resume plus a job description (file, URL, or literal text) and produces a tailored, one-page, ATS-friendly resume for that company, saved under version control with a JD snapshot and analysis notes.

**Architecture:** A thin LLM-orchestrated skill (`.claude/skills/tailor-resume/SKILL.md`) sits between two small, swappable adapter scripts: `scripts/fetch_jd.py` (input adapter - file/URL/text today, extensible to a future Chrome extension source without touching the skill) and `scripts/save_application.py` (output adapter - filesystem + git today, extensible to a future DB sink via a new script or `--sink` flag). The skill itself does the resume-tailoring reasoning (job-description analysis, bullet rewriting, LaTeX generation, one-page enforcement) using the existing `master/` resume as the point-in-time source of truth.

**Tech Stack:** Python 3 stdlib + `requests` + `beautifulsoup4` for `fetch_jd.py`; Python 3 stdlib only for `save_application.py`; `pdflatex` (already installed, used via `~/.claude/skills/latex-document-skill/scripts/compile_latex.sh`) for resume compilation; git for version control (already initialized in this repo).

## Global Constraints

- One page max per tailored resume - every generated `.tex`/`.pdf` must pass `pdfinfo <file>.pdf | grep Pages` showing `Pages: 1` before being saved; trim and recompile if not, never save a >1 page PDF (spec §7).
- No fabrication - every claim in a tailored resume must trace back to the master resume or the JD; the tailoring skill may rephrase/reorder/emphasize but never invent metrics, technologies, or responsibilities (spec §3, §7).
- Author `.tex` first, then compile to `.pdf` - never edit or hand-author a PDF directly (repo convention established for the master resume, carried into the pipeline).
- Company slug format: lowercase, non-alphanumeric runs collapsed to a single hyphen, leading/trailing hyphens stripped (spec §5.3, §6).
- Re-tailoring the same company overwrites `artifacts/tailored/<slug>/` in place - git history is the version log, not parallel timestamped directories (spec §7).
- One git commit per tailored application, message format `Tailor resume for <Company>` (spec §5.3, decided during brainstorming).
- No formal automated test suite for this feature - the approved spec (§9) treats this as YAGNI given the small, mostly I/O-glue, single-user scope. Each task below substitutes **manual verification steps** (exact commands + expected output) in place of a pytest TDD cycle. This intentionally deviates from this skill's usual TDD default; the deviation is scoped to this plan only, per the user-approved spec.
- Global CLAUDE.md conventions still apply: no em dash in any generated or written prose (use a plain "-"); one full sentence per line in long-form Markdown docs.
- Spec of record: `docs/superpowers/specs/2026-07-06-tailor-resume-pipeline-design.md` - every task below implements one or more numbered sections of that spec; consult it directly if a task's instructions seem ambiguous.

---

## Task Index

Execute in this order - later tasks depend on files earlier tasks create.

1. [Task 1: `scripts/fetch_jd.py`](2026-07-06-tailor-resume-pipeline/task-1-fetch-jd.md) - JD input adapter (file/URL/text → JSON on stdout). No dependencies.
2. [Task 2: `scripts/save_application.py`](2026-07-06-tailor-resume-pipeline/task-2-save-application.md) - output adapter (files → `artifacts/tailored/<slug>/` + git commit). No dependencies on Task 1; can be built in parallel.
3. [Task 3: `.claude/skills/tailor-resume/SKILL.md`](2026-07-06-tailor-resume-pipeline/task-3-tailor-resume-skill.md) - orchestration skill. Depends on Task 1 and Task 2 (invokes both scripts by their exact CLI contracts).
4. [Task 4: `CLAUDE.md` update](2026-07-06-tailor-resume-pipeline/task-4-claude-md-docs.md) - repo documentation refresh. Depends on Tasks 1-3 existing so it can document them accurately.
5. [Task 5: End-to-end verification](2026-07-06-tailor-resume-pipeline/task-5-e2e-verification.md) - full `/tailor-resume` run against a real job posting. Depends on Tasks 1-4 all being complete.

**Out of scope for this plan** (tracked in spec §8 as future extension points, not built now): Chrome extension JD source, database output sink, and the future application-tracking system that would read `meta.json` across `artifacts/tailored/*/` (spec §8, T8 - deliberately deferred, no task file exists for it).

## Self-Review Notes

- **Spec coverage:** §5.1 → Task 1; §5.2 → Task 3; §5.3 → Task 2; §6 (directory/naming) → Tasks 2 & 3; §7 (error handling) → Tasks 1, 2, 3, 5; §8 (future extension points) → called out explicitly in Task 1/2 interfaces and in "Out of scope" above; §9 (testing strategy) → Global Constraints + manual verification steps in every task; §10 (T1-T7) → mapped 1:1 into Tasks 1-5 below (T1+T2→Task1, T3+T4→Task2, T5→Task3, T6→Task4, T7→split across Tasks 1/2/5); T8 → explicitly excluded.
- **Placeholder scan:** every task file below contains complete, runnable code for every step - no TBD/TODO/"add error handling" placeholders.
- **Type consistency:** `fetch_jd.py`'s stdout JSON shape (`text`, `source_type`, `source`, `fetched_at`) defined in Task 1 is consumed verbatim by Task 3's orchestration steps and by `save_application.py`'s `--source-type`/`--source` flags defined in Task 2 - verified matching across both task files.
