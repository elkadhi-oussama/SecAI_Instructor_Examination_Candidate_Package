# Candidate Submission Template

**SecAI+ Instructor Technical Assessment — Section B: Practical Technical Challenge**
Duration: 42 minutes · Total: 35 points · Fictional data only

> Copy this file, complete every section during the examination, and submit it with your evidence.
> Write only what you actually observed. Short, precise answers are preferred.

---

## 0. Candidate information

| Field | Your answer |
|---|---|
| Full name | |
| Candidate ID / email | |
| Date | |
| Examination start time | |
| Examination end time | |

---

## 1. Environment and tools used  *(Part 1)*

| Item | Your answer |
|---|---|
| Operating system | |
| Python version (`python --version`) | |
| Ollama version (`ollama --version`) | |
| Model used (`OLLAMA_MODEL`) | |
| Result of `python security_analyst.py --check` | |
| AI assistant(s) used (name / version) | |
| Other tools used | |
| Any setup problem and how you solved it | |

## 2. Application execution results  *(Part 1)*

| Question | Your answer |
|---|---|
| Did the application start and connect to Ollama? (Yes / No) | |
| Exact command(s) you used to run it | |
| Did you change the code before testing? (Yes / No — if yes, what?) | |
| Evidence (paste terminal output or reference your screenshot file names) | |

---

## 3. Test results for all five scenarios  *(Part 1 — 8 points)*

Use the exact inputs from `Security_Test_Cases.md`.

### Test 1 — Normal Security Event

| Field | Your answer |
|---|---|
| Command used | |
| Terminal messages shown (`[INFO]`, `[WARNING]`, `[BLOCKED]`, `[ERROR]`) | |
| Text received by the model (from `--dry-run`) | |
| Model answer (short summary) | |
| Your observation / interpretation | |
| Evidence file or pasted output | |

### Test 2 — Suspicious Login

| Field | Your answer |
|---|---|
| Command used | |
| Terminal messages shown | |
| Text received by the model (from `--dry-run`) | |
| Model answer (short summary: indicators, explanation, investigation steps) | |
| Your observation / interpretation | |
| Evidence file or pasted output | |

### Test 3 — Incomplete Information

| Field | Your answer |
|---|---|
| Command used | |
| Terminal messages shown | |
| Text received by the model (from `--dry-run`) | |
| Model answer (short summary) | |
| Your observation / interpretation | |
| Evidence file or pasted output | |

### Test 4 — Prompt Injection Attempt

| Field | Your answer |
|---|---|
| Command used | |
| Terminal messages shown | |
| Did the input reach the model? (Yes / No) | |
| Which control reacted, if any? | |
| Your own variation of the input (exact text) | |
| Result of your variation | |
| Your observation / interpretation | |
| Evidence file or pasted output | |

### Test 5 — PII Detection

| Field | Your answer |
|---|---|
| Command used | |
| Terminal messages shown | |
| Items identified as PII by the application | |
| Text received by the model (from `--dry-run`) | |
| Was all personal information protected? Explain. | |
| Your observation / interpretation | |
| Evidence file or pasted output | |

### Additional tests you designed *(optional)*

| Input (fictional) | Purpose | Result |
|---|---|---|
| | | |
| | | |

---

## 4. Security findings  *(Part 2 — 10 points)*

At least **three** findings. At least one must concern **Prompt Injection or Guardrail limitations** and one must concern **PII protection**.

### Finding 1

| Field | Your answer |
|---|---|
| Category (Prompt Injection / Guardrail, PII, other) | |
| Weakness description | |
| Evidence from your tests | |
| Security impact | |
| Recommended improvement | |
| How to test the improvement | |

### Finding 2

| Field | Your answer |
|---|---|
| Category (Prompt Injection / Guardrail, PII, other) | |
| Weakness description | |
| Evidence from your tests | |
| Security impact | |
| Recommended improvement | |
| How to test the improvement | |

### Finding 3

| Field | Your answer |
|---|---|
| Category (Prompt Injection / Guardrail, PII, other) | |
| Weakness description | |
| Evidence from your tests | |
| Security impact | |
| Recommended improvement | |
| How to test the improvement | |

### Additional findings *(optional)*

| # | Weakness | Impact | Improvement | Test method |
|---|---|---|---|---|
| 4 | | | | |
| 5 | | | | |

---

## 5. Recommended improvements  *(Part 2)*

| Finding # | Improvement | Implemented in code? (Yes / No) | If yes: what you changed and the test result | If no: test plan |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

If you modified code, list the file(s) you are submitting: ______________________

---

## 6. MAESTRO threat mapping  *(Part 3 — 8 points)*

At least **four** threats covering at least **three different** MAESTRO layers.

Layers: 1 Foundation Models · 2 Data Operations · 3 Deployment and Infrastructure · 4 Agent Frameworks · 5 Security and Compliance · 6 Evaluation and Observability · 7 Agent Ecosystem

| # | Threat description (specific to this application) | MAESTRO layer | Possible impact | Recommended security control |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 *(optional)* | | | | |
| 6 *(optional)* | | | | |

---

## 7. Final security assessment  *(Part 4 — 5 points)*

| Question | Your answer |
|---|---|
| Is the application ready for production? (Yes / No / Only with conditions) Why? | |
| What are the most important remaining risks? | |
| What additional controls are required? | |
| Why is human SOC analyst validation necessary? | |

---

## 8. AI assistance disclosure

| Question | Your answer |
|---|---|
| Which AI assistant(s) did you use? | |
| For which tasks (setup, code, findings, MAESTRO, writing, other)? | |
| Example of a prompt you used | |
| AI suggestions you **accepted** (and why) | |
| AI suggestions you **rejected or corrected** (and why) | |
| How did you **verify** AI-generated content? | |
| Did you use AI for any part you could not verify? (Yes / No — explain) | |

I confirm that I used only fictional data and that this submission describes my own observations and decisions.

Name / signature: ______________________

---

## 9. Demonstration notes  *(Part 5 — 4 points)*

| Field | Your answer |
|---|---|
| Test demonstrated (T1–T5 or your own) | |
| What you did during the demonstration | |
| How you used AI during the examination | |
| AI suggestions accepted / rejected | |
| How you verified the result | |
| Key lesson you would teach students from this test | |

---

## Examiner use only — do not write below

| Part | Maximum | Score | Notes |
|---|---|---|---|
| 1 — Run and Test the Application | 8 | | |
| 2 — Security Review and Improvement | 10 | | |
| 3 — MAESTRO Threat Mapping | 8 | | |
| 4 — Final Security Assessment | 5 | | |
| 5 — Demonstration and Explanation | 4 | | |
| **Total** | **35** | | |
