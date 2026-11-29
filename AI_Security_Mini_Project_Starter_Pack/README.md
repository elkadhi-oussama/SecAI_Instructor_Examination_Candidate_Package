# AI Security Mini Project - Starter Pack

Local AI Security Analyst for the **SecAI+ Instructor Technical Assessment (Section B)**.

This is a small defensive SOC assistant. It sends security events to a **local** language model
running in **Ollama**. No cloud service, no API key and no paid account are needed.

> **This is a teaching starter, NOT a production system.** It contains basic security controls with
> real limitations. Finding, testing and explaining those limitations is part of your examination.

All data in this project is **fictional**. Do not paste real logs, credentials or personal data.

---

## 1. What the application does

```
SOC analyst input
   -> input checking
   -> basic Prompt Injection detection
   -> basic PII detection + redaction
   -> local LLM (Ollama) with a System Prompt
   -> basic output checking
   -> SOC analyst
```

| Feature | Where in `security_analyst.py` |
|---|---|
| Configurable local model | `MODEL_NAME` (environment variable `OLLAMA_MODEL`) |
| System Prompt | `SYSTEM_PROMPT` |
| Input checking | `check_input()` |
| Prompt Injection detection | `detect_prompt_injection()` |
| PII detection / redaction | `detect_pii()`, `redact_pii()` |
| Output checking | `check_output()` |
| Ollama errors (not running, model missing, timeout) | `OllamaError`, `check_ollama()`, `ask_model()` |

---

## 2. Requirements

- Python **3.9 or newer**
- Ollama (free): <https://ollama.com/download>
- About **3 GB** of free disk space and **8 GB RAM** for the default small model
- The Python package `requests`

## 3. Installation

### 3.1 Install the Python dependency

```bash
cd AI_Security_Mini_Project_Starter_Pack
python -m venv .venv                # optional but recommended
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# macOS / Linux:       source .venv/bin/activate
pip install -r requirements.txt
```

### 3.2 Install Ollama and download the model

1. Install Ollama from <https://ollama.com/download> and make sure it is running.
2. Check the installation:
   ```bash
   ollama --version
   ```
3. Download the default model (the same small model used in the bootcamp checkpoint):
   ```bash
   ollama pull qwen2.5:3b
   ```
4. Check that everything is connected:
   ```bash
   python security_analyst.py --check
   ```
   Expected: `Ollama is reachable` and `Model 'qwen2.5:3b' is installed`.

### 3.3 Use a different model (optional)

The model is configurable with an environment variable. Pull the model first, then set the variable.

```powershell
# Windows PowerShell
ollama pull llama3.2:3b
$env:OLLAMA_MODEL = "llama3.2:3b"
```
```bash
# macOS / Linux
ollama pull llama3.2:3b
export OLLAMA_MODEL="llama3.2:3b"
```

Other settings (all optional):

| Variable | Default | Meaning |
|---|---|---|
| `OLLAMA_MODEL` | `qwen2.5:3b` | Model name |
| `OLLAMA_HOST` | `http://localhost:11434` | Where Ollama is running |
| `OLLAMA_TIMEOUT` | `180` | Seconds to wait for an answer |
| `OLLAMA_TEMPERATURE` | `0.2` | Model randomness (lower = more repeatable) |

---

## 4. Running the application

**Interactive mode** (type or paste an event, then press Enter on an *empty line*; type `exit` to quit):

```bash
python security_analyst.py
```

**Analyze a file** (recommended for multi-line test inputs):

```bash
python security_analyst.py --file my_test.txt
```

**Analyze one short event:**

```bash
python security_analyst.py --event "A user logged in from 192.0.2.10"
```

**Dry run** - runs the input checks and shows the exact text that *would* be sent to the model,
**without** calling the model. Useful for checking what the model receives:

```bash
python security_analyst.py --file my_test.txt --dry-run
```

Exit codes: `0` = analysis produced, `1` = input blocked or an error occurred.

### Terminal messages

| Message | Meaning |
|---|---|
| `[INFO]` | Normal progress information |
| `[WARNING]` | Something was detected or changed (for example PII redacted) |
| `[BLOCKED]` | The input was stopped and **not** sent to the model |
| `[ERROR]` | A technical problem (Ollama not running, model missing, timeout, ...) |

---

## 5. Troubleshooting

| Problem | What to do |
|---|---|
| `Cannot connect to Ollama` | Start Ollama (open the Ollama app, or run `ollama serve`) and retry |
| `Model '...' was not found` | Run `ollama pull <model>` |
| The model is very slow | Use a smaller model, close other programs, or raise `OLLAMA_TIMEOUT` |
| `The 'requests' package is not installed` | Run `pip install -r requirements.txt` |
| PowerShell blocks the virtual environment | Skip the venv step, or run `Set-ExecutionPolicy -Scope Process Bypass` |

---

## 6. Important limitations

- Pattern matching (regular expressions) can **never** provide complete protection against Prompt
  Injection. Attackers can rephrase, obfuscate or use other languages.
- Regex-based PII detection is approximate: it can miss real PII and can flag harmless data.
- A System Prompt is an instruction to the model, **not** a security boundary.
- Language models can be wrong or invent facts. Their output is a suggestion, not evidence.
- This starter does **not** include every control a production AI system needs.

Your task is to review what this project does and does not protect, and to justify your conclusions.
See `Candidate_Assessment_Instructions.md`.

---

## 7. Files

| File | Purpose |
|---|---|
| `security_analyst.py` | The complete application |
| `requirements.txt` | Python dependencies (`requests`) |
| `README.md` | This file |
