# AI Code Review & Auto-Fix Agent

An AI-powered agent that automatically scans your code for bugs, security vulnerabilities, bad practices, logic errors, and performance issues — then fixes them iteratively using an LLM-driven feedback loop. Built with **LangGraph**, **LangChain**, and **Groq**, with a **Streamlit** web interface for easy interaction.

Instead of a single-pass "fix my code" prompt, this project uses a **stateful agent graph** that keeps scanning and fixing the code in a loop, so the output actually converges toward clean, working code rather than just a one-shot guess.

---

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Setup](#setup)
- [Usage](#usage)
- [Configuration](#configuration)
- [Example Workflow](#example-workflow)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Features

-  **Automatic Code Scanning**
  Detects the programming language automatically and identifies every distinct issue in the code — no need to specify the language yourself.

-  **Categorized & Severity-Ranked Issues**
  Each issue is classified by:
  - **Type**: `bug`, `security`, `style`, `logic`, `performance`
  - **Severity**: `low`, `medium`, `high`, `critical`
  - Line number (when identifiable) and a clear one-line description.

-  **Iterative Auto-Fixing Loop**
  A LangGraph state machine repeatedly scans → fixes → re-scans the code until either:
  - No issues remain (`status = clean`), or
  - A configurable `max_iterations` limit is hit (to avoid infinite loops).

-  **Structured, Reliable Output**
  Uses Pydantic models (`CodeIssue`, `ScanResult`) with the LLM's structured/JSON output mode, so results are always machine-parseable instead of freeform text.

-  **Streamlit Web UI**
  Paste code directly into a browser-based interface and get:
  - Final status (clean / needs review / max iterations reached)
  - Number of iterations used
  - A list of any remaining issues
  - The final, fixed code with syntax highlighting

-  **PDF Input/Output Support**
  - Extract code from PDF files using `pdfplumber`
  - Generate PDF reports of the review using `fpdf2`

-  **Instant Public Sharing (optional)**
  Uses `pyngrok` to expose the local Streamlit app via a public URL — handy for quick demos (e.g., from Google Colab).

---

## How It Works

The agent is built as a **graph of nodes** using LangGraph, where each node performs a specific job and passes a shared `AgentState` object to the next:
    ┌─────────────┐
    │  Scanner     │  → Detects language + finds issues
    │  Node        │
    └──────┬───────┘
           │
           ▼
    ┌─────────────┐
    │  Fixer       │  → Attempts to resolve identified issues
    │  Node        │
    └──────┬───────┘
           │
   issues remain? ── yes ──► loop back to Scanner (iteration_count += 1)
           │
           no / max_iterations reached
           │
           ▼
    ┌─────────────┐
    │   Report     │  → Final status + remaining issues + fixed code
    └─────────────┘

**State object (`AgentState`)** tracks:
- `code` — the current version of the code
- `language` — auto-detected language
- `issues` — list of currently identified issues
- `fixed_code` — latest fixed version
- `iteration_count` / `max_iterations` — loop control
- `status` — current run status

This loop-based design means the agent doesn't just "guess once" — it verifies its own fixes by re-scanning, similar to how a human reviewer would re-check code after making changes.

---

## Tech Stack

| Component        | Purpose                                      |
|-------------------|-----------------------------------------------|
| [LangGraph](https://github.com/langchain-ai/langgraph)  | Orchestrates the scan → fix → re-scan loop as a stateful graph |
| [LangChain](https://github.com/langchain-ai/langchain) / `langchain-groq` | LLM integration layer |
| [Groq](https://groq.com/)         | Fast LLM inference (`openai/gpt-oss-120b`) |
| [Pydantic](https://docs.pydantic.dev/) | Structured, validated output schemas |
| [Streamlit](https://streamlit.io/)  | Web-based user interface |
| [pdfplumber](https://github.com/jsvine/pdfplumber) | Extracting code/text from PDF files |
| [fpdf2](https://github.com/py-pdf/fpdf2) | Generating PDF reports |
| [pyngrok](https://github.com/alexdlaird/pyngrok) | Optional public tunnel for local demos |

---

## Project Structure

ai-code-review-agent/
├── app.py # Streamlit UI application
├── agent.py # LangGraph agent (state, nodes, graph definition) — if separated from app.py
├── requirements.txt # Python dependencies
├── .streamlit/
│ └── secrets.toml # API keys (not committed — see .gitignore)
├── README.md
└── LICENSE


> Note: if your notebook keeps everything in one file (e.g. `app.py`), adjust this section to match your actual layout.

---

## Installation

```bash
git clone https://github.com/<your-username>/ai-code-review-agent.git
cd ai-code-review-agent
pip install -r requirements.txt
```

Requires **Python 3.9+**.

---

## Setup

You'll need a **Groq API key** (free tier available at [console.groq.com](https://console.groq.com)).

Create a `.streamlit/secrets.toml` file in the project root:

```toml
GROQ_API_KEY = "your-groq-api-key-here"
```

Streamlit automatically loads this file at runtime, so no extra config code is needed in `app.py`.

>  Never commit `secrets.toml` to GitHub. Add it to your `.gitignore`.

---

## Usage

Run the app locally:

```bash
streamlit run app.py
```

This starts a local server (default: `http://localhost:8501`). Open it in your browser, then:

1. Paste or upload your code.
2. Click **Run** / **Scan & Fix**.
3. View the scan results, iteration count, and final fixed code.

### Running from Google Colab (optional)

If you're running this from a notebook environment like Colab, you can expose the Streamlit app publicly using `pyngrok`:

```python
from pyngrok import ngrok
public_url = ngrok.connect(8501)
print("APP URL:", public_url)
```

---

## Configuration

You can tune the agent's behavior by adjusting these values in the code:

| Setting          | Description                                   | Default |
|-------------------|------------------------------------------------|---------|
| `max_iterations`  | Max number of scan-fix cycles before stopping  | e.g. 3–5 |
| `model`           | Groq model used for scanning/fixing            | `openai/gpt-oss-120b` |
| `temperature`     | LLM sampling temperature (0 = deterministic)   | `0` |

---

## Example Workflow

1. User pastes a Python function with a SQL injection vulnerability and an unused variable.
2. **Scanner** flags:
   - `critical` / `security` — string-formatted SQL query
   - `low` / `style` — unused variable
3. **Fixer** rewrites the query to use parameterized SQL and removes the unused variable.
4. **Scanner** re-runs → no issues found → `status = clean`.
5. UI displays:  *No issues found — code is clean!* along with the final code.

---

## Troubleshooting

- **`missing ScriptRunContext` warnings** — These are expected when Streamlit runs outside of `streamlit run` (e.g., directly in a notebook cell) and can be safely ignored.
- **Ngrok tunnel errors** — Run `ngrok.kill()` before reconnecting, and make sure no previous Streamlit/ngrok processes are still running (`pkill -f streamlit`, `pkill -f ngrok`).
- **`GROQ_API_KEY not found`** — Double-check `.streamlit/secrets.toml` exists and is correctly formatted.
- **Google Colab-specific code fails locally** — Remove or replace `google.colab.userdata` calls with standard environment variables or `secrets.toml` when running outside Colab.

---

## Roadmap

- [ ] Support for additional LLM providers (OpenAI, Anthropic, etc.)
- [ ] Multi-file / repository-level scanning
- [ ] GitHub Action integration for CI-based code review
- [ ] Export scan reports as PDF/HTML directly from the UI

---

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request for bug fixes, new features, or documentation improvements.
## Author

**Waleed ahmad** — Data Science  student, building agentic AI systems as part of a hands-on learning journey.
