# phoenix-security-agent
AI-powered prototype that detects vulnerabilities in GitHub repositories. Automated remediation and verification in progress.
# 🐦‍🔥 Phoenix Security Agent

An AI-powered prototype that scans GitHub repositories for security vulnerabilities.

> **Status:** Early prototype. Detection works on a limited set of vulnerability types. Automated remediation and verification are still in development.

## Workflow

| Stage | What it does | Status |
|---|---|---|
| Detection (Red Team) | Finds potential vulnerabilities | Working (limited) |
| Validation | Tests whether a finding is exploitable | In development |
| Remediation (Blue Team) | Generates patches | In development |
| Verification | Checks that a patch fixes the issue | In development |
| Self-correction | Retries failed fixes | In development |

## Early test: PyGoat

Phoenix was run on [PyGoat](https://github.com/adeyosemanputra/pygoat), an intentionally vulnerable Django application.

- **Reported findings:** 6 (path traversal, code injection, hardcoded secrets)
- **Successfully fixed and verified:** 0
- **Precision and recall:** not yet measured

## Getting Started

```bash
git clone https://github.com/NadaElaasar/phoenix-security-agent.git
cd phoenix-security-agent
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # Windows: copy .env.example .env
```

Add your keys to `.env`, then run:

```bash
<your run command>
```

## Known Limitations

- False positives, for example matches inside tests or docstrings.
- Some code injection (`eval`) findings are mislabeled as XSS.
- Some generated patches are identical to the original code.
- Verification currently fails for all findings.

## Roadmap

- [ ] AST-based detection to reduce false positives
- [ ] Correct vulnerability classification
- [ ] Reject patches that do not change the code
- [ ] Sandboxed exploit validation
- [ ] Benchmark against Semgrep and Bandit

## Responsible Use

Only scan repositories you own or have permission to test. Review every finding and patch manually before using it.

## Author

**Nada Nabil Elaasar**, Cybersecurity student, Faculty of AI, Menoufia University
[GitHub](https://github.com/NadaElaasar) · [LinkedIn](https://linkedin.com/in/nada-nabil-07895a328)
