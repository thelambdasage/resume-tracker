# Task 1: `scripts/fetch_jd.py`

Part of: [Tailor-Resume Pipeline Implementation Plan](../2026-07-06-tailor-resume-pipeline.md)

**Goal of this task:** a standalone CLI script that fetches job description text from exactly one of a file, a URL, or literal text, and prints a single JSON object to stdout describing what it fetched.

## Files

- Create: `scripts/fetch_jd.py`
- Create: `scripts/requirements.txt`

## Interfaces

- Consumes: nothing (this is the pipeline's entry point).
- Produces: a CLI invoked as `python3 scripts/fetch_jd.py (--file PATH | --url URL | --text TEXT)`, mutually exclusive and one required. On success it prints exactly one line of JSON to stdout with this shape and exits 0:

  ```json
  {"text": "...", "source_type": "file", "source": "/path/to/jd.txt", "fetched_at": "2026-07-06T12:34:56Z"}
  ```

  `source_type` is one of `"file"`, `"url"`, `"text"`. `source` is the original path/URL, or the literal string `"inline"` when `source_type` is `"text"`. `fetched_at` is UTC, `%Y-%m-%dT%H:%M:%SZ` format. On any failure it prints a human-readable message to stderr and exits non-zero, printing nothing to stdout. Task 3 (the `tailor-resume` skill) invokes this script via `subprocess` and parses this exact JSON shape from stdout.

## Steps

- [ ] **Step 1: Create `scripts/requirements.txt`**

  ```
  requests>=2.31
  beautifulsoup4>=4.12
  ```

- [ ] **Step 2: Confirm dependencies are importable**

  Run: `python3 -c "import requests, bs4; print('ok')"`
  Expected: `ok` (this repo's environment already has both installed; if it prints an `ImportError` instead, run `pip install -r scripts/requirements.txt` first)

- [ ] **Step 3: Write `scripts/fetch_jd.py`**

  ```python
  #!/usr/bin/env python3
  """Fetch job description text from a file, a URL, or literal text.

  Prints a single JSON object to stdout: {"text", "source_type", "source", "fetched_at"}.
  Exits non-zero with a message on stderr if fetching or extraction fails.
  """
  import argparse
  import json
  import re
  import sys
  from datetime import datetime, timezone

  import requests
  from bs4 import BeautifulSoup


  def fetch_from_file(path):
      with open(path, "r", encoding="utf-8") as f:
          return f.read()


  def fetch_from_url(url):
      headers = {"User-Agent": "Mozilla/5.0 (compatible; resume-tracker-fetch-jd/1.0)"}
      response = requests.get(url, headers=headers, timeout=15)
      response.raise_for_status()
      soup = BeautifulSoup(response.text, "html.parser")
      for tag in soup(["script", "style", "noscript"]):
          tag.decompose()
      text = soup.get_text(separator="\n")
      text = re.sub(r"\n\s*\n+", "\n\n", text)
      text = re.sub(r"[ \t]+", " ", text)
      return text.strip()


  def build_result(text, source_type, source):
      return {
          "text": text,
          "source_type": source_type,
          "source": source,
          "fetched_at": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
      }


  def main():
      parser = argparse.ArgumentParser(
          description="Fetch job description text from a file, URL, or literal text."
      )
      group = parser.add_mutually_exclusive_group(required=True)
      group.add_argument("--file", help="Path to a file containing the JD text.")
      group.add_argument("--url", help="URL of the job posting page.")
      group.add_argument("--text", help="Literal JD text.")
      args = parser.parse_args()

      try:
          if args.file:
              text = fetch_from_file(args.file)
              source_type, source = "file", args.file
          elif args.url:
              text = fetch_from_url(args.url)
              source_type, source = "url", args.url
          else:
              text = args.text
              source_type, source = "text", "inline"
      except FileNotFoundError:
          print(f"error: file not found: {args.file}", file=sys.stderr)
          sys.exit(1)
      except requests.exceptions.RequestException as e:
          print(
              f"error: could not fetch URL {args.url} ({e}) - paste the JD as --text instead",
              file=sys.stderr,
          )
          sys.exit(1)

      if not text or not text.strip():
          print("error: extracted job description text is empty", file=sys.stderr)
          sys.exit(1)

      print(json.dumps(build_result(text.strip(), source_type, source)))


  if __name__ == "__main__":
      main()
  ```

- [ ] **Step 4: Make it executable**

  Run: `chmod +x scripts/fetch_jd.py`

- [ ] **Step 5: Manually verify the `--text` path**

  Run: `python3 scripts/fetch_jd.py --text "Backend engineer role requiring Python and Kubernetes."`
  Expected: a single JSON line where `text` equals the input string, `source_type` is `"text"`, `source` is `"inline"`, and `fetched_at` looks like `"2026-07-06T..."`.

- [ ] **Step 6: Manually verify the `--file` path**

  Run:
  ```bash
  echo "Backend engineer role. Requires Python, Kubernetes, distributed systems experience." > /tmp/sample_jd.txt
  python3 scripts/fetch_jd.py --file /tmp/sample_jd.txt
  ```
  Expected: JSON with `text` equal to the file's content, `source_type` `"file"`, `source` `"/tmp/sample_jd.txt"`.

- [ ] **Step 7: Manually verify the `--url` path**

  Run: `python3 scripts/fetch_jd.py --url https://example.com`
  Expected: JSON with `source_type` `"url"`, `source` `"https://example.com"`, and `text` containing the visible page copy (e.g. "Example Domain") with no `<script>`/`<style>` content leaking through.

- [ ] **Step 8: Manually verify failure paths**

  Run: `python3 scripts/fetch_jd.py --file /nonexistent/path.txt; echo "exit=$?"`
  Expected: stderr message `error: file not found: /nonexistent/path.txt`, `exit=1`.

  Run: `python3 scripts/fetch_jd.py --text "   "; echo "exit=$?"`
  Expected: stderr message `error: extracted job description text is empty`, `exit=1`.

  Run: `python3 scripts/fetch_jd.py --file /tmp/sample_jd.txt --url https://example.com; echo "exit=$?"`
  Expected: argparse mutually-exclusive-group error on stderr, non-zero exit.

- [ ] **Step 9: Commit**

  ```bash
  git add scripts/fetch_jd.py scripts/requirements.txt
  git commit -m "Add fetch_jd.py JD input adapter"
  ```
