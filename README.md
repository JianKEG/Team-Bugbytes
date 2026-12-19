# Team BugBytes · CCSFEN1L Software Engineering

**Proposed thesis:** _TBA._

This repository holds Team BugBytes' laboratory work, proposal artifacts, and proof-of-concept spike for CCSFEN1L Software Engineering (2nd Term, A.Y. 2026-2027).
## Team

| Developers| Roles |
| --- | --- |
|Jian Kristian Gapatan | Project Lead/Scrum Master |
| Alfonso Gabriel Abrenilla| Technical Lead, QA |
| Zairiel Clarion| Research & Data Lead

Roles, norms, and the conflict process are in [`CHARTER.md`](CHARTER.md). Thesis ideas from every lab are in [`TOPIC_BANK.md`](TOPIC_BANK.md).

## Repository layout

```text
.
├── README.md                           # this file
├── CHARTER.md                          # team charter
├── TOPIC_BANK.MD                       # one entry per lab
├── LICENSE
├── .gitignore
├── docs/
│   ├──  topic_bank_submission.tex      # midterm lab submission (topic bank)              
└── labs/
    ├── lab01/ ... lab3/
```

The proposal itself is written on Overleaf (IEEE template), and references are kept in our shared Zotero library.

## Getting started

```bash
git clone https://github.com/JianKEG/Team-Bugbytes
cd Team-Bugbytes
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pytest                             # runs the spike's tests
```

Lab notebooks run in Google Colab. Open them from `labs/labNN/` with **File > Open notebook > GitHub**.

## How we work

- **Branching:** GitHub flow. `main` is protected. Every change goes through a branch and a pull request.
- **Branch names:** `feature/<issue>-<short-name>`, `fix/<issue>-<short-name>`, or `docs/<short-name>`. For example, `feature/23-int8-export`.
- **Pull requests:** at least one approving review and a passing CI run before merging. Link the issue with `Closes #23`.
- **Commits:** short, imperative messages, for example `Add int8 export script`.
- **Board:** every task is an issue on our GitHub Projects board (Backlog, To Do, In Progress, In Review, Done).
- **Secrets:** never commit API keys, passwords, or raw photos with farmer details. Use environment variables, and keep local secret files in `.gitignore`.

A story is done only when it meets the Definition of Done in [`CHARTER.md`](CHARTER.md#6-quality-standards).

## Labs

| Lab | Paradigm | Folder | Status |
| --- | --- | --- | --- |
| 01 | Paradigm scan and toolchain setup | [`labs/lab01`](labs/lab01) | Done |
| 02 | Classical machine learning pipeline | [`labs/lab02`](labs/lab02) | Done |
| 03 | Transfer learning for image classification | [`labs/lab03`](labs/lab03) | Done |
| 04 | Retrieval-augmented generation | [`labs/lab04`](labs/lab04) | TBD |
| 05 | Agents and a responsible AI audit | [`labs/lab05`](labs/lab05) | TBD |
| 06 | Qubits and quantum circuits | [`labs/lab06`](labs/lab06) | TBD |
| 07 | Quantum algorithms and post-quantum cryptography | [`labs/lab07`](labs/lab07) | TBD |
| 08 | Deploy a model to the edge | [`labs/lab08`](labs/lab08) | TBD |
| 09 | Attack, defend, or federate | [`labs/lab09`](labs/lab09) | TBD |
| 10 | Emerging paradigms and spike demo | [`labs/lab10`](labs/lab10) | TBD |
| 11 | Proof-of-concept showcase | [`labs/lab11`](labs/lab11) | TBD |

## Proof of concept

_TBD._

## Use of AI tools

We use AI assistants for brainstorming, coding help, and language editing. Each lab's `REPORT.md` says what we used them for. We can explain every line we submit, and we check every cited source ourselves.

## License

Code in this repository is released under the MIT License (see `LICENSE`).