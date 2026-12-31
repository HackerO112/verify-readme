<img src=".github/readme-cover.svg" width="100%" alt="VeriCode — Do the examples still run?" />

[Visual tour](#tour)　·　[Getting Started](#guide-1)　·　[How It Works](#guide-2)　·　[Caveats](#guide-3)

# VeriCode

VeriCode extracts Python snippets, resolves their dependencies and reports which examples still run. Use trusted code only. A Python virtual environment separates packages but does not sandbox code execution.

> **Read failures carefully**  
> A missing file or an example that expects earlier setup can fail even when the documented API still works. Check the traceback before editing the docs.

<sub>I built this project with substantial help from AI tools, from early design through code and revisions.</sub>

---

<a name="tour"></a>

## Inspect a documentation example

<a href=".github/walkthrough.jpg"><img src=".github/walkthrough.jpg" width="100%" alt="VeriCode showing the scan controls and detected Python examples." /></a>

<sub>Streamlit screenshot with a local sample HTML page. The example URL is a placeholder and the scan did not execute code.</sub>

1. Enter a trusted documentation URL and select **Scan page**.
2. Expand each result to inspect its code and dependencies.
3. Verify only the snippets you trust, then review failures and export the report.

<a name="guide-1"></a>

## 🚀 Getting Started

```bash
pip install -r requirements.txt
streamlit run app.py
```

That's it. A browser tab opens. Drop in a URL. Watch the magic.

---

<a name="guide-2"></a>

## ⚙️ How It Works

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐     ┌──────────────┐
│   URL Input  │────▶│  Scrape & Parse  │────▶│  Resolve Deps   │────▶│  Execute in  │
│             │     │  <pre> blocks    │     │  AST → PyPI     │     │  throwaway   │
└─────────────┘     │  >>> → script    │     │  latest versions│     │  virtualenv  │
                    └──────────────────┘     └─────────────────┘     └──────┬───────┘
                                                                            │
                    ┌──────────────────┐     ┌─────────────────┐           │
                    │  Freshness       │◀────│  Diagnose       │◀──────────┘
                    │  Report          │     │  Classify       │
                    │  · Score         │     │  tracebacks     │
                    │  · Per-snippet   │     │  plain English  │
                    │  · MD / JSON dl  │     │  explanations   │
                    └──────────────────┘     └─────────────────┘
```

### 1. Scrape — *only what matters*
- Targets `<pre>` blocks exclusively — no navigation soup, no inline code noise.
- Doctest/REPL transcripts (`>>> `) are automatically converted to plain scripts; expected output is dropped.
- Non-Python blocks are filtered out via `ast.parse` — if it doesn't parse, it doesn't run.

### 2. Resolve Dependencies — *AST → PyPI, no guessing*
- Top-level imports extracted via AST, mapped to real PyPI distribution names:

| Import | Resolves To |
|--------|-------------|
| `bs4` | `beautifulsoup4` |
| `PIL` | `Pillow` |
| `cv2` | `opencv-python` |
| `sklearn` | `scikit-learn` |
| `yaml` | `PyYAML` |


- Stdlib imports are ignored entirely.
- `pip install` lines found on the page are used as a secondary signal.
- Latest version numbers are pulled live from the **PyPI JSON API**.

### 3. Execute — *clean room, every time*
- One cached virtualenv **per unique dependency set**.
- `pip install --upgrade` to guarantee *latest* packages.
- Snippet runs as a subprocess in a temp `cwd` with its own timeout.
- 🌐 **Network blocked by default** — toggle in the sidebar if needed.

### 4. Diagnose — *not just "it failed"*

Every traceback is classified into a human-readable category:

| Diagnosis | Meaning |
|-----------|---------|
| 🔴 Removed / Renamed API | The function or class no longer exists in the latest version |
| 🔴 Dropped Keyword Argument | An argument was removed or renamed |
| 🟡 Missing Module | A sub-module was reorganized or removed |
| 🟡 Network / Credential Required | Snippet needs API keys or internet access |
| 🟠 Non-Terminating | Example runs past the timeout |
| 🔵 Fragment Dependency | Snippet relies on variables defined in earlier code on the page |

---

## 🧩 Handling the Hardest False Failure

Docs often show `import x` once, then omit it in later snippets. Two modes fix this:

| Mode | Behavior |
|------|----------|
| **Re-add imports** *(default on)* | Prepends only the needed `import` statements — lightweight, no side effects |
| **Chain snippets** | Runs all earlier snippets as setup before the current one — thorough but slower |

---

<a name="guide-3"></a>

## ⚠️ Caveats

> **Security first.** Snippets execute as your local user in a temp directory.
> Only scan sources you trust.

- Very heavy dependencies (`torch`, `tensorflow`, `jax`, …) are **skipped** rather than installed — nobody has time for that.
- Snippets that mutate global state or depend on a specific file tree will fail even if the code is "fresh" — this is by design.
- Some docs use syntax highlighting classes instead of `<pre>` — those snippets won't be found.

---

<div align="center">
  
**built by a student who asked AI the right questions**

*Your docs are lying to your users. VeriCode catches them in the act.*

</div>

---

## 🆓 Free alternative to paid tools

VeriCode is free to run locally. It replaces paid documentation platforms and CI checks for keeping Python examples working:

| Paid tool | What people pay for | Free alternative in VeriCode |
| :--- | :--- | :--- |
| **ReadMe.com** | Paid API-documentation plans | Free freshness checks for Python code samples before you publish docs |
| **Mintlify Pro** | Paid docs platform with advanced workflows | Free local scan that finds broken snippets against the latest packages |
| **GitBook paid plans** | Subscription for hosted documentation | Free Markdown-friendly checker with no account or hosted lock-in |
| **Document360** | Paid knowledge-base platform | Free reproducible virtualenv test runs and clear failure diagnostics |
| **Archbee** | Paid docs workspace | Free standalone Streamlit check with import re-add and snippet chaining |
