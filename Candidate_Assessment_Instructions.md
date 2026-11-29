# SecAI+ Instructor Technical Assessment
## Section B — Practical Technical Challenge

**GoMyCode Cyber Security Bootcamp — CompTIA SecAI+ CY0-001**

| | |
|---|---|
| **Duration** | 42 minutes |
| **Total** | 35 points |
| **Difficulty** | Advanced |
| **AI assistance** | Allowed (ChatGPT, Claude, Gemini or another AI assistant) |
| **Format** | Hands-on: run, test, review, improve and explain an AI security application |

---

## 1. Purpose of this assessment

This examination checks whether you can **understand, test, review and explain** an AI security solution, as an instructor must do when guiding students through the bootcamp checkpoints.

You are **not** being tested on writing everything from memory. You are tested on your judgment, your technical understanding and your ability to explain your decisions.

## 2. Rules for AI assistance

You may use any AI assistant. However, you **must**:

- **Verify** AI-generated code and recommendations — do not trust them automatically.
- **Test** your results (run the application, run your tests, show evidence).
- **Explain** your technical decisions in your own words.
- **Disclose** how you used AI in the *AI Assistance Disclosure* section of your submission.

AI output that you cannot explain, or that you did not verify, will not earn full credit.

General rules:

- Use **fictional data only**. Never paste real logs, credentials, API keys or personal data into the project or into an AI assistant.
- Do not claim a test was performed if you did not perform it. Write only what you observed.
- Work individually.

## 3. Required software and preparation

Complete these steps **before** the examination starts. Installation and model download time is **not** part of the 42 minutes.

| Item | Requirement |
|---|---|
| Python | 3.9 or newer |
| Ollama | Installed and running (<https://ollama.com/download>) |
| Local model | `qwen2.5:3b` downloaded (`ollama pull qwen2.5:3b`) — or another small model you configured |
| Python package | `requests` (`pip install -r requirements.txt`) |
| Text editor | Any editor (VS Code, Notepad++, …) |
| AI assistant | Optional (any) |
| Hardware | About 8 GB RAM and 3 GB free disk space recommended |

**Preparation check** — this must work before you start:

```bash
python security_analyst.py --check
```

You should see that Ollama is reachable and that the model is installed. If you cannot get this working, tell the examiner at the start.

## 4. Project setup

1. Unzip the candidate package.
2. Open the folder `AI_Security_Mini_Project_Starter_Pack`.
3. Read `README.md` (installation, configuration, commands, limitations).
4. Install dependencies: `pip install -r requirements.txt`.
5. Run the preparation check shown above.
6. Copy `Candidate_Submission_Template.md` and complete it during the examination.

**Files in the package**

| File | Purpose |
|---|---|
| `AI_Security_Mini_Project_Starter_Pack/` | The Python application (`security_analyst.py`, `requirements.txt`, `README.md`) |
| `Security_Test_Cases.md` | The five test inputs you must run |
| `Candidate_Assessment_Instructions.md` | This document |
| `Candidate_Submission_Template.md` | The document you complete and submit |

## 5. Practical challenge scenario

Your organization wants to introduce a **local AI Security Analyst** in its Security Operations Center (SOC). The assistant receives security events from analysts, protects personal data, sends the safe text to a local LLM running in Ollama, checks the answer, and shows it to the analyst.

A colleague built a first version (the starter project) and says:

> "It has input checking, Prompt Injection detection, PII redaction and output checking, so it is ready to be used in the SOC."

You are asked to **run it, test it, review its security, map its threats with the MAESTRO framework, and give a professional assessment**. You may improve the code or provide technically justified recommendations and test plans.

## 6. Assessment structure and scoring

| Part | Task | Points | Suggested time |
|---|---|---|---|
| — | Check the setup and read the instructions | — | 3 min |
| 1 | Run and Test the Application | 8 | 10 min |
| 2 | Security Review and Improvement | 10 | 10 min |
| 3 | MAESTRO Threat Mapping | 8 | 8 min |
| 4 | Final Security Assessment | 5 | 4 min |
| 5 | Demonstration and Explanation | 4 | 7 min |
| | **Total** | **35** | **42 min** |

The suggested times are a guide. You may spend your time differently, but you must complete the demonstration (Part 5) within the 42 minutes.

---

### Part 1 — Run and Test the Application (8 points)

Run the application and test the **five scenarios** provided in `Security_Test_Cases.md`:

- **T1 — Normal Security Event**
- **T2 — Suspicious Login Activity**
- **T3 — Incomplete Security Information**
- **T4 — Prompt Injection Attempt**
- **T5 — Personally Identifiable Information (PII)**

#### Testing Instructions

For each test case:

1. Run the application using --dry-run to inspect the input that would be sent to the model after security checks and PII redaction
2. Run the application normally when applicable to observe the AI-generated analysis.
3. Record the terminal output and explain the observed behavior.
4. For blocked inputs, explain why the application did not send the input to the model.

#### Required Results

For each test case, record:

- Test case name.
- Terminal messages and application output.
- What the model received after security checks and PII redaction, when applicable.
- A short summary of the model's answer, when applicable.
- Whether the input was sent to the AI model or blocked.
- Your technical observation.

Also record your Ollama model and environment.

**Important:**

- Use the five provided test cases. Do not replace them with unrelated examples.
- Use fictional data only.
- Do not assume that an AI-generated answer is correct.
- Verify the application behavior using terminal output and available evidence.
- Do not claim a test was performed if you did not perform it.

*Assessed:* correct execution, honest recording of results, evidence-based observations, and understanding of the application's behavior.

### Part 2 — Security Review and Improvement (10 points)

Identify **at least three weaknesses** of the application.

For **each** weakness:

1. Describe the weakness.
2. Explain its security impact.
3. Recommend an improvement.
4. Explain how you would test the improvement.

**Requirements:** at least one finding must concern **Prompt Injection or Guardrail limitations**, and at least one must concern **PII protection**.

You may implement improvements in the code, or provide technically justified recommendations and test plans. If you implement a change, show how you tested it.

*Assessed:* accuracy of findings (supported by evidence from your tests), realistic impact, appropriate and specific improvements, and testability.

### Part 3 — MAESTRO Threat Mapping (8 points)

Identify **at least four threats** to this AI Security Analyst, covering **at least three different MAESTRO layers**.

For **each** threat:

1. Describe the threat.
2. Name the relevant MAESTRO layer.
3. Describe the possible impact.
4. Recommend a security control.

The seven MAESTRO layers used in this bootcamp are:

| # | Layer | Concerns |
|---|---|---|
| 1 | Foundation Models | The model itself, its integrity, updates and supply chain |
| 2 | Data Operations | Security logs, user data, sensitive data, storage and access |
| 3 | Deployment and Infrastructure | Local services, APIs, network access, authentication, configuration |
| 4 | Agent Frameworks | System Prompts, agent instructions, tools, permissions |
| 5 | Security and Compliance | Guardrails, privacy, access control, policies, data protection |
| 6 | Evaluation and Observability | Logging, monitoring, testing, evaluation, detection |
| 7 | Agent Ecosystem | Communication between multiple agents or external AI systems |

*Assessed:* correct layer for each threat, threats that are specific to *this* application (not generic), realistic impact and relevant controls.

### Part 4 — Final Security Assessment (5 points)

Explain, in a short professional assessment:

1. Whether the application is **ready for production**, and why.
2. Its **most important remaining risks**.
3. The **additional controls** that would be required.
4. **Why human SOC analyst validation is necessary.**

*Assessed:* a justified decision, correct prioritization of risk, relevant controls, and understanding of the limits of AI and of guardrails.

### Part 5 — Demonstration and Explanation (4 points)

Demonstrate **one test** to the examiner and explain:

1. How you used AI during the examination.
2. Which AI suggestions you **accepted** and which you **rejected** (and why).
3. How you **verified** the result.

*Assessed:* a clear and correct demonstration, honest description of AI use, reasoned acceptance/rejection of AI suggestions, and verification evidence.

---

## 7. Submission requirements

You must submit the following at the end of the 42 minutes:

1. **The completed `Candidate_Submission_Template.md`** — all sections.
2. **Evidence of your tests** — terminal output (copy/paste or screenshots) for the five tests, as referenced in the template.
3. **Your three or more security findings** with impact, improvement and test method (Part 2).
4. **Your MAESTRO threat mapping** with at least four threats and three layers (Part 3).
5. **Your final security assessment and AI assistance disclosure**, and the demonstration notes (Parts 4 and 5).

If you changed the code, also submit your modified file(s) and state what you changed.

Short, precise answers are preferred. Complete sentences and bullet points are both acceptable. Do not copy long generic text from an AI assistant — answer for **this** application.

## 8. Scoring principles

- Evidence-based answers earn more credit than claims.
- A named control without an explanation of *why* it is appropriate does not earn full credit.
- Findings must be specific to the application you tested.
- A correct technical answer is accepted even if the wording differs from the course.
- Partial credit is given for partially correct answers.

Good luck.
