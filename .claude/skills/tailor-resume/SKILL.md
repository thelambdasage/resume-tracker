---
name: tailor-resume
description: Tailor Arnab's master resume to one job posting and save a one-page tailored resume, JD notes and analysis under artifacts/tailored/<slug>/. Used by LifeOS scripts/skills/tailor.sh and runnable by hand.
---

# Tailor a resume to one job

Inputs (given in the prompt): a job record (id, title, company, url, location, fit) and an output directory `artifacts/tailored/<slug>/`.
Work in the `resume-tracker` repo root (the prompt may give it as an absolute path: then use absolute paths under it).
Never touch `artifacts/master/` or any other directory under `artifacts/tailored/`.
Never run git commands.

## Steps

1. Read `CLAUDE.md`, `artifacts/master/ArnabDey_Resume_Master.md` and `artifacts/master/ArnabDey_Resume_Master.tex`.
   The master is the only source of facts about Arnab.
2. Open the job `url` with WebFetch and read the posting.
   If the page cannot be read, is expired, or has no job description, create nothing and finish with `TAILOR FAILED: <reason>`.
   Never tailor from the title or the `fit` line alone.
3. Create the output directory and write `job_description.md`.
   Header: company, title, location, url, fetched date, and a note that the text was paraphrased from the posting.
   Body: responsibilities, required and preferred qualifications, tech stack, in your own words and short.
4. Write `analysis.md`: match level, requirements Arnab meets (with the master evidence), honest gaps, keywords, and notes (years asked, location, onsite days, pay).
5. Tailor, then write `<slug>_Resume.md` and `<slug>_Resume.tex`.
   Use `ArnabDey_Resume_Master.tex` as the template: keep its preamble and commands, and replace only the content of the summary, experience bullets, personal projects and skills.
   - Allowed: reorder, reword, shorten, drop, and reorder skills, to foreground what the posting asks for.
   - Forbidden: any employer, title, tool, skill, number or claim that is not in the master.
     Do not claim a skill the posting wants but the master lacks; list it as a gap in `analysis.md`.
     Where facts conflict, the master wins.
     AWS means only EC2, SSM and Secrets Manager (from the personal projects).
   - Keep the structure: summary, Wayfair full-time (3 to 4 bullets), Wayfair internship (2 bullets), Amuse Labs (1 bullet), Personal Projects (Vantage and Meridian, 1 bullet each, most relevant first), skills, education.
   - Write a plain dash "-", never an em dash. The master itself still contains em dashes (`—` in the `.md`, `---` in the `.tex`): replace every one with " - " in the md and `-` in the tex. Before compiling, grep both files for `—`, `---` and `textemdash` and fix any hit. `--` en dashes in date ranges are fine.
   - Bullets are quantified and outcome-led, in the master's voice.
6. Compile in the output directory with `pdflatex -interaction=nonstopmode <slug>_Resume.tex`, then delete the `.aux`, `.log` and `.out` files.
   `pdfinfo <slug>_Resume.pdf` must say `Pages: 1`.
   If it is 2, trim (drop the weakest bullet, shorten the summary) and recompile, up to 3 times.
   If it still is not 1 page, delete the output directory and finish with `TAILOR FAILED: does not fit one page`.
7. Write `meta.json` with: company, slug, job_id, title, url, generated_at (UTC ISO 8601), jd_source_type (`url`), jd_source (the url).
8. Finish with one line: `TAILORED <output dir>`.
