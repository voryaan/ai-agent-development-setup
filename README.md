# Python 3.13.9 + VS Code + uv + Jupyter + AI Provider API Setup

**Practical course session | Estimated duration: 75–100 minutes**

This guide prepares a clean Python project, creates a VS Code Jupyter notebook, configures four API credentials, and tests Gemini, OpenAI, LangSmith tracing, and Tavily Search.

> **Version choice:** This course pins Python **3.13.9**. Python.org may offer newer 3.13 patch releases; use 3.13.9 when reproducing this exact course environment.

## 1. Official download links

| Resource | Link |
|---|---|
| Python 3.13.9 | https://www.python.org/downloads/release/python-3139/ |
| VS Code | https://code.visualstudio.com/ |
| VS Code Python docs | https://code.visualstudio.com/docs/languages/python |
| VS Code Jupyter docs | https://code.visualstudio.com/docs/datascience/jupyter-notebooks |
| uv installation | https://docs.astral.sh/uv/getting-started/installation/ |
| uv + Jupyter | https://docs.astral.sh/uv/guides/integration/jupyter/ |
| Gemini API keys | https://aistudio.google.com/apikey |
| Gemini API docs | https://ai.google.dev/gemini-api/docs |
| OpenAI API keys | https://platform.openai.com/api-keys |
| OpenAI quickstart | https://developers.openai.com/api/docs/quickstart |
| LangSmith | https://smith.langchain.com/ |
| LangSmith docs | https://docs.smith.langchain.com/ |
| Tavily dashboard | https://app.tavily.com/ |
| Tavily Python SDK | https://github.com/tavily-ai/tavily-python |

API key creation does not guarantee free usage. Check each provider's current quotas, pricing, billing and model availability.


## macOS Homebrew setup (recommended walkthrough)

This section gives Mac users a Homebrew-based installation path. Homebrew is a package manager for macOS.

### A. Install Homebrew

1. Open the official site: https://brew.sh/
2. Open Terminal.
3. Run the installation command shown on the official Homebrew website. The current command is:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

4. Follow the installer's prompts.
5. Complete the **Next steps** shown at the end of the installation. These add Homebrew to your shell PATH.

For Apple Silicon Macs, Homebrew is normally installed under `/opt/homebrew`. For Intel Macs, it is normally under `/usr/local`.

Verify:

```bash
brew --version
brew doctor
```

If `brew` is not found, follow the exact PATH setup instructions printed by the Homebrew installer or at https://docs.brew.sh/Installation.

### B. Install the exact Python 3.13.9 version

**Important version distinction:** `brew install python@3.13` installs the Python 3.13 formula version currently maintained by Homebrew. It may be a later 3.13 patch release, not exactly 3.13.9. Do not use it if the course environment must match Python 3.13.9 exactly.

To install the exact patch release using Homebrew to install `pyenv`:

```bash
brew update
brew install pyenv
```

Add pyenv initialization to the shell configuration.

For the default zsh shell on macOS:

```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo '[[ -d "$PYENV_ROOT/bin" ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init - zsh)"' >> ~/.zshrc
```

Restart Terminal, or reload the configuration:

```bash
source ~/.zshrc
```

Install Python 3.13.9:

```bash
pyenv install 3.13.9
```

Verify:

```bash
pyenv versions
pyenv shell 3.13.9
python --version
```

Expected:

```text
Python 3.13.9
```

For a project, `pyenv local 3.13.9` can pin the version in that folder. In this guide, the project is also pinned through uv in Section 6.

If the pyenv build fails, consult its macOS build guidance:
https://github.com/pyenv/pyenv/wiki#suggested-build-environment

### C. Install VS Code with Homebrew

```bash
brew install --cask visual-studio-code
```

Open VS Code:

```bash
open -a "Visual Studio Code"
```

Then install the Python, Jupyter and Pylance extensions described in Section 3.

### D. Install uv with Homebrew

```bash
brew install uv
```

Verify:

```bash
uv --version
```

Use either the Homebrew installation or the standalone uv installer in Section 4; you do not need both.

### E. Install Git (optional but useful for course projects)

```bash
brew install git
git --version
```

### Homebrew quick reference

| Task | Command |
|---|---|
| Update Homebrew metadata | `brew update` |
| Check Homebrew | `brew doctor` |
| Install pyenv | `brew install pyenv` |
| Install exact Python | `pyenv install 3.13.9` |
| Install VS Code | `brew install --cask visual-studio-code` |
| Install uv | `brew install uv` |
| Install Git | `brew install git` |

Official Homebrew documentation: https://docs.brew.sh/

## 2. Install Python 3.13.9

### macOS

For a Homebrew-based Mac installation, follow the dedicated **macOS Homebrew setup** section above. It uses `pyenv` installed through Homebrew to install the exact Python 3.13.9 patch release. A direct `brew install python@3.13` may install a newer 3.13.x patch version.

1. Open https://www.python.org/downloads/release/python-3139/
2. Download **macOS 64-bit universal2 installer**.
3. Open the `.pkg` file and complete installation.
4. Open a new Terminal.

```bash
python3.13 --version
which python3.13
```

Expected version:

```text
Python 3.13.9
```

The universal2 installer supports Apple Silicon and Intel Macs.

### Windows

1. Open the Python 3.13.9 release page above.
2. Download **Windows installer (64-bit)**.
3. Run it; enable **Add Python to PATH** if offered.
4. Open a new PowerShell window.

```powershell
py -3.13 --version
```

Expected: `Python 3.13.9`.

### Linux

Install Python 3.13.9 using the method suitable for your distribution. Do not replace your distribution-managed system Python.

```bash
python3.13 --version
```

If the command is not found, reopen the terminal and check the installation/PATH. On Windows, use `py -3.13`.

## 3. Install Visual Studio Code

Download: https://code.visualstudio.com/

Install these Microsoft extensions in VS Code (`Cmd+Shift+X` on macOS; `Ctrl+Shift+X` on Windows/Linux):

- **Python** — `ms-python.python`
- **Jupyter** — `ms-toolsai.jupyter`
- **Pylance** — `ms-python.vscode-pylance`

Extension links:

- https://marketplace.visualstudio.com/items?itemName=ms-python.python
- https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter
- https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance

Open **Terminal → New Terminal** inside VS Code.

## 4. Install uv

Official guide: https://docs.astral.sh/uv/getting-started/installation/

### macOS / Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Alternative on macOS with Homebrew:

```bash
brew install uv
```

### Windows PowerShell

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Alternative with WinGet:

```powershell
winget install --id=astral-sh.uv -e
```

Close and reopen the terminal, then verify:

```bash
uv --version
```

If `uv` is not found, restart the terminal and check the PATH instructions in the official uv guide.

## 5. Understand the requested uv tool commands

These install standalone command-line tools in uv-managed tool environments:

```bash
uv tool install jupyter
uv tool install ipykernel
uv tool install --with notebook jupyter-core
```

You can demonstrate them to explain `uv tool install`. However, a globally installed `ipykernel` tool is **not a replacement** for installing `ipykernel` into the project's `.venv`.

For VS Code to run a notebook with the project's interpreter, install `ipykernel` as a project development dependency in Section 8. This is the workflow recommended by uv's Jupyter guide: https://docs.astral.sh/uv/guides/integration/jupyter/

## 6. Create the project

### macOS / Linux

```bash
mkdir ai-development-setup
cd ai-development-setup
```

### Windows PowerShell

```powershell
mkdir ai-development-setup
cd ai-development-setup
```

Initialize the project with the requested Python version:

```bash
uv init --python 3.13.9
uv python pin 3.13.9
```

If uv does not already have this Python version, install it:

```bash
uv python install 3.13.9
uv python pin 3.13.9
```

## 7. Create and activate `.venv`

Create the virtual environment:

```bash
uv venv --python 3.13.9
```

Activate on macOS / Linux:

```bash
source .venv/bin/activate
```

Activate on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Verify:

```bash
python --version
python -c "import sys; print(sys.executable)"
```

The version should be `3.13.9`, and the executable path should be inside this project's `.venv`.

If PowerShell blocks activation, you can still run commands with `uv run ...` without activating the environment. Avoid broad machine-wide execution-policy changes just for this lesson.

## 8. Install project packages

Run from the project root:

```bash
uv add --dev ipykernel
uv add python-dotenv google-genai openai langsmith tavily-python
```

Optional browser-based JupyterLab:

```bash
uv add --dev jupyterlab
```

Synchronize and verify:

```bash
uv sync
uv pip list
```

| Package | Purpose |
|---|---|
| `ipykernel` | Makes this project environment available as a notebook kernel |
| `python-dotenv` | Loads values from `.env` |
| `google-genai` | Google Gen AI Python SDK |
| `openai` | OpenAI Python SDK |
| `langsmith` | LangSmith tracing SDK |
| `tavily-python` | Tavily Search SDK |
| `jupyterlab` | Optional browser-based notebook interface |

## 9. Open the folder in VS Code

From the project directory:

```bash
code .
```

If `code` is unavailable on macOS: open VS Code → `Cmd+Shift+P` → run **Shell Command: Install 'code' command in PATH**. Open a new terminal and retry.

## 10. Create the sample notebook

In VS Code:

1. Press `Cmd+Shift+P` (macOS) or `Ctrl+Shift+P` (Windows/Linux).
2. Select **Create: New Jupyter Notebook**.
3. Save as `01_api_provider_testing.ipynb`.
4. Click **Select Kernel**.
5. Choose **Python Environments**.
6. Select this project's `.venv` interpreter.

Typical paths:

- macOS/Linux: `.venv/bin/python`
- Windows: `.venv\Scripts\python.exe`

Create and run this first cell:

```python
import sys

print("Python version:", sys.version)
print("Python executable:", sys.executable)
```

Confirm Python 3.13.9 and a path inside `.venv`.

Check installed packages in another cell:

```python
from importlib.metadata import version

packages = [
    "ipykernel",
    "python-dotenv",
    "google-genai",
    "openai",
    "langsmith",
    "tavily-python",
]

for package in packages:
    print(f"{package}: {version(package)}")
```

If a package is missing, run `uv sync` in the terminal and restart the notebook kernel.

## 11. Create the four API keys

### 11.1 Gemini

1. Open https://aistudio.google.com/apikey
2. Sign in.
3. Create/select a project if prompted.
4. Create an API key and store it securely.

Docs: https://ai.google.dev/gemini-api/docs

### 11.2 OpenAI

1. Open https://platform.openai.com/api-keys
2. Sign in to the developer platform.
3. Select the appropriate project.
4. Create a secret key and copy it securely.

Docs: https://developers.openai.com/api/docs/quickstart

**Note:** A ChatGPT subscription and OpenAI API billing are separate.

### 11.3 LangSmith

1. Open https://smith.langchain.com/
2. Sign in or create an account.
3. Open workspace settings and locate API keys.
4. Create an API key with suitable permissions.
5. Store it securely.

LangSmith is used for tracing/observability, not as a chat model provider.

Docs: https://docs.smith.langchain.com/

### 11.4 Tavily

1. Open https://app.tavily.com/
2. Sign in or create an account.
3. Locate the API key section.
4. Copy and store the key securely.

SDK: https://github.com/tavily-ai/tavily-python

## 12. Configure `.env` and `.gitignore`

Create a `.env` file in the project root:

```dotenv
GEMINI_API_KEY=replace_with_your_gemini_key
OPENAI_API_KEY=replace_with_your_openai_key
LANGSMITH_API_KEY=replace_with_your_langsmith_key
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=python-api-provider-testing
TAVILY_API_KEY=replace_with_your_tavily_key
```

Replace each placeholder with the real key. Do not add spaces around `=`.

Create `.gitignore`:

```gitignore
.venv/
.env
.ipynb_checkpoints/
__pycache__/
*.py[cod]
```

Never commit `.env` or publish keys in notebooks, screenshots, recordings or Git repositories. If a key is exposed, revoke it and create a replacement.

### Load keys in the notebook

Run this cell after creating/updating `.env`:

```python
import os
from dotenv import load_dotenv

load_dotenv(override=True)

required_keys = [
    "GEMINI_API_KEY",
    "OPENAI_API_KEY",
    "LANGSMITH_API_KEY",
    "TAVILY_API_KEY",
]

for name in required_keys:
    print(f"{name}: {'Loaded' if os.getenv(name) else 'MISSING'}")
```

This checks that credentials are present without printing their values.

## 13. Test Gemini

SDK docs: https://googleapis.github.io/python-genai/

Create a Markdown cell titled `Test 1 — Google Gemini API`, then run:

```python
import os
from google import genai

gemini_key = os.getenv("GEMINI_API_KEY")
if not gemini_key:
    raise RuntimeError("GEMINI_API_KEY is missing. Check .env.")

gemini_client = genai.Client(api_key=gemini_key)

gemini_response = gemini_client.models.generate_content(
    model="gemini-3.8-flash",
    contents="Explain Model Context Protocol in five simple bullet points."
)

print(gemini_response.text)
```

Expected: a text response from Gemini.

If this model ID is unavailable to your account/API version, check the current model list in Google AI Studio or the Gemini documentation and replace only the `model` value.

## 14. Test OpenAI

Docs: https://developers.openai.com/api/docs/quickstart

Create a Markdown cell titled `Test 2 — OpenAI API`, then run:

```python
import os
from openai import OpenAI

openai_key = os.getenv("OPENAI_API_KEY")
if not openai_key:
    raise RuntimeError("OPENAI_API_KEY is missing. Check .env.")

openai_client = OpenAI(api_key=openai_key)

openai_response = openai_client.responses.create(
    model="gpt-6.2-astra",
    input="Explain Model Context Protocol in five simple bullet points."
)

print(openai_response.output_text)
```

Expected: a text response from OpenAI.

If the model is not enabled for the API project, choose a model available in the account and update the `model` argument.

## 15. Test LangSmith tracing

Reference: https://reference.langchain.com/python/langsmith

LangSmith is not a separate language model. This example traces an OpenAI request using the LangSmith `@traceable` decorator.

Create a Markdown cell titled `Test 3 — LangSmith tracing`, then run:

```python
import os
from openai import OpenAI
from langsmith import traceable

if not os.getenv("LANGSMITH_API_KEY"):
    raise RuntimeError("LANGSMITH_API_KEY is missing.")
if not os.getenv("OPENAI_API_KEY"):
    raise RuntimeError("OPENAI_API_KEY is missing.")

os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_PROJECT"] = "python-api-provider-testing"

traced_client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

@traceable(name="OpenAI notebook test")
def ask_openai_with_tracing(question: str) -> str:
    result = traced_client.responses.create(
        model="gpt-6.2-astra",
        input=question
    )
    return result.output_text

answer = ask_openai_with_tracing(
    "What is LangSmith and why is tracing useful?"
)
print(answer)
```

### Verify the trace

1. Run the cell successfully.
2. Open https://smith.langchain.com/
3. Select the `python-api-provider-testing` project.
4. Open the latest run/trace and inspect its input/output.

If no trace appears, verify the LangSmith key, workspace, project, endpoint/region configuration and notebook errors. A successful OpenAI response alone does not prove that tracing succeeded.

## 16. Test Tavily Search

SDK: https://github.com/tavily-ai/tavily-python

Create a Markdown cell titled `Test 4 — Tavily Search API`, then run:

```python
import os
from tavily import TavilyClient

tavily_key = os.getenv("TAVILY_API_KEY")
if not tavily_key:
    raise RuntimeError("TAVILY_API_KEY is missing. Check .env.")

tavily_client = TavilyClient(api_key=tavily_key)

search_response = tavily_client.search(
    query="Model Context Protocol official documentation",
    max_results=3
)

for index, result in enumerate(search_response.get("results", []), start=1):
    print(f"\nResult {index}")
    print("Title:", result.get("title"))
    print("URL:", result.get("url"))
    print("Content:", result.get("content"))
```

Expected: up to three search results with titles, URLs and content snippets.

## 17. Optional: launch JupyterLab in a browser

If you installed JupyterLab in Section 8:

```bash
uv run jupyter lab
```

Open the local URL printed in the terminal. Stop the server with `Ctrl+C`.

For this course, the primary workflow remains VS Code + the `.venv` notebook kernel.

## 18. Final project structure

```text
ai-development-setup/
│
├── .venv/
├── .env
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
└── 01_api_provider_testing.ipynb
```

`.venv` and `.env` are local machine files. Do not include them in a public GitHub repository or a downloadable student project.

## 19. Troubleshooting

### `python3.13: command not found`

- Confirm Python 3.13.9 installation completed.
- Open a new terminal.
- Check PATH and the executable location.
- On Windows, try `py -3.13 --version`.

### `uv: command not found`

- Restart the terminal after installation.
- Follow the PATH instructions in https://docs.astral.sh/uv/getting-started/installation/
- Verify with `uv --version`.

### Wrong Python version in `.venv`

From the project root:

```bash
uv python install 3.13.9
uv python pin 3.13.9
uv venv --python 3.13.9 --clear
uv sync
uv run python --version
```

### VS Code cannot find the notebook kernel

- Run `uv sync`.
- Reopen the notebook.
- Select **Select Kernel → Python Environments**.
- Choose the Python executable inside `.venv`.
- Restart the notebook kernel.

Guide: https://docs.astral.sh/uv/guides/integration/jupyter/

### `ModuleNotFoundError`

Confirm the notebook is using `.venv`, run `uv sync` in the project terminal, then restart the kernel.

### API authentication error

- Confirm the key belongs to the correct provider.
- Check for accidental spaces in `.env`.
- Re-run `load_dotenv(override=True)`.
- Restart the kernel.
- Check provider project access, quota and billing.
- Revoke/replace any exposed key.

### Model not found / access denied

Model IDs and account access can change. Check the provider's current model list and use an enabled model; update only the `model` argument.

### LangSmith trace missing

- Confirm `LANGSMITH_API_KEY` is loaded.
- Confirm `LANGSMITH_TRACING=true`.
- Execute the decorated function.
- Check the correct workspace and project.
- Inspect notebook exceptions and endpoint/region configuration.

## 20. Recording checklist

- [ ] Download and install Python 3.13.9.
- [ ] Verify Python version.
- [ ] Download and install VS Code.
- [ ] Install Python, Jupyter and Pylance extensions.
- [ ] Install and verify uv.
- [ ] Demonstrate the three requested `uv tool install` commands.
- [ ] Explain why project `ipykernel` is still required.
- [ ] Create the project folder and initialize uv.
- [ ] Pin Python 3.13.9 and create `.venv`.
- [ ] Activate and verify `.venv`.
- [ ] Install project dependencies.
- [ ] Create `01_api_provider_testing.ipynb`.
- [ ] Select `.venv` as the notebook kernel.
- [ ] Create Gemini, OpenAI, LangSmith and Tavily keys.
- [ ] Create `.env` and `.gitignore`.
- [ ] Verify keys without printing secrets.
- [ ] Test Gemini and show its response.
- [ ] Test OpenAI and show its response.
- [ ] Test LangSmith and show the trace in the dashboard.
- [ ] Test Tavily and show search results.
- [ ] Show the final project structure.

## 21. Official references

1. Python 3.13.9 release — https://www.python.org/downloads/release/python-3139/
2. VS Code Python — https://code.visualstudio.com/docs/languages/python
3. VS Code Jupyter — https://code.visualstudio.com/docs/datascience/jupyter-notebooks
4. uv installation — https://docs.astral.sh/uv/getting-started/installation/
5. uv + Jupyter — https://docs.astral.sh/uv/guides/integration/jupyter/
6. Google Gen AI SDK — https://googleapis.github.io/python-genai/
7. Gemini API — https://ai.google.dev/gemini-api/docs
8. OpenAI API quickstart — https://developers.openai.com/api/docs/quickstart
9. LangSmith Python reference — https://reference.langchain.com/python/langsmith
10. Tavily Python SDK — https://github.com/tavily-ai/tavily-python

---

**Session outcome:** Learners finish with a Python 3.13.9 project, a working VS Code notebook, credentials loaded securely from `.env`, and independent tests for Gemini, OpenAI, LangSmith tracing and Tavily Search.
