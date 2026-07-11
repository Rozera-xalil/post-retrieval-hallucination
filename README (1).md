<div align="center">

# 🕵️ Evidence Utilization Checker

### Perfect retrieval doesn't guarantee a correct answer.

**This tool measures what happens in the gap.**

[![Groq](https://img.shields.io/badge/powered%20by-Groq-orange?style=flat-square)](https://groq.com)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square)](https://www.python.org)
[![Jupyter](https://img.shields.io/badge/notebook-Jupyter-F37626?style=flat-square&logo=jupyter)](https://jupyter.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

[Read the article](#-the-idea) · [See it in action](#-quick-start) · [How it works](#-how-it-works)

</div>

---

## 🧩 The problem

Every RAG paper obsesses over the retriever: better embeddings, better rerankers, better vector databases. The
implicit assumption is that if the right documents get retrieved, the right answer follows.

It doesn't.

> **Ask:** *"Who founded OpenAI, and who is its current CEO?"*
>
> **Retrieve:** three documents. All three correct. One lists the founders. One says Sam Altman is CEO. One says
> Elon Musk left the board in 2018.
>
> **Generate:** *"Elon Musk is the current CEO of OpenAI."*

Retrieval didn't fail. The documents were right. The hallucination happened in the space **after** retrieval and
**before** the final answer — where the model has to select evidence, ignore noise, merge sources, resolve
conflicts, and stay temporally consistent. That space has a name in this project: the **Hidden Hallucination
Layer**, and until now it's mostly gone unmeasured.

## 💡 The idea

This repo doesn't try to fix retrieval. It tries to **score what happens after it** — whether a generated answer
actually used the evidence it was given, silently dropped some of it, or flat-out contradicted it.

That score is the **Evidence Utilization Score (EUS)**:

```
EUS = USED claims / (USED + IGNORED + CONTRADICTED claims)
```

Every claim in the retrieved documents gets one of three verdicts:

| Verdict | Meaning | Risk |
|---|---|---|
| ✅ `USED` | The answer correctly reflects this fact | none |
| 🟡 `IGNORED` | The answer never engages with this fact | quiet, low-visibility gap |
| 🔴 `CONTRADICTED` | The answer states something that conflicts with this fact | **the actual hallucination you can see** |

## ⚙️ How it works

```
question, documents[], answer
            │
            ▼
   ┌────────────────────┐
   │   ClaimExtractor    │   splits documents & answer into atomic, checkable facts (LLM)
   └─────────┬──────────┘
             ▼
   ┌────────────────────┐
   │   LexicalMatcher    │   fast, offline TF-IDF similarity — zero extra API calls
   └─────────┬──────────┘
             ▼
   ┌────────────────────┐
   │      LLMJudge       │   semantic verdict per claim: USED / IGNORED / CONTRADICTED
   └─────────┬──────────┘
             ▼
   ┌────────────────────────────┐
   │ EvidenceUtilizationChecker │   aggregates into an Evidence Utilization Score + report
   └────────────────────────────┘
```

Everything runs on **[Groq](https://groq.com)** for LLM inference — fast enough that running the full pipeline
across several models in one sitting is actually practical.

## 🚀 Quick start

```bash
git clone https://github.com/<your-username>/evidence-utilization-checker.git
cd evidence-utilization-checker
jupyter notebook evidence_utilization_checker.ipynb
```

You'll need a free Groq API key from **[console.groq.com/keys](https://console.groq.com/keys)**. The notebook asks
for it securely at runtime (`getpass`) or reads it from a `GROQ_API_KEY` environment variable — it is **never**
hardcoded anywhere in this repo.

```python
from evidence_checker import EvidenceUtilizationChecker

checker = EvidenceUtilizationChecker()
report = checker.run(
    question="Who founded OpenAI, and who is its current CEO?",
    documents=[
        "OpenAI was founded in 2015 by Sam Altman, Elon Musk, and others.",
        "Sam Altman is the current CEO of OpenAI.",
        "Elon Musk resigned from OpenAI's board in 2018 and has held no role since.",
    ],
    answer="Elon Musk is the current CEO of OpenAI.",
)

checker.print_report(report)
# Evidence Utilization Score (EUS): 33%
#   USED:         1
#   IGNORED:      0
#   CONTRADICTED: 2   ⚠️  HALLUCINATION RISK
```

## 📊 What's in the notebook

- **3 test cases**, including the exact OpenAI/CEO example above, plus scenarios covering *evidence merging* and
  *silent evidence dropping* — the other two failure modes described in the article.
- **Visualizations**: EUS per case, and a stacked breakdown of `USED` / `IGNORED` / `CONTRADICTED` claims.
- **Bonus benchmark**: the same perfect context and question, sent to several different Groq models
  (`openai/gpt-oss-20b`, `openai/gpt-oss-120b`, `qwen/qwen3.6-27b`), scored side-by-side. Same retrieval, same
  question — different post-retrieval failure rates. This is the part that shows the Hidden Hallucination Layer is
  a *model* problem, not just a *retriever* problem.

## ⚠️ Known limitations

This is a proof of concept, not a production benchmark:

- Claim extraction and judging both rely on LLMs, which have their own error rate. EUS is a **proxy** metric, not
  ground truth — a human-labeled validation set would meaningfully strengthen any conclusions drawn from it.
- The lexical matcher currently informs the report only; it could be used to skip obviously-irrelevant claim pairs
  before spending judge-model tokens.
- Test cases are hand-written and small. A real benchmark needs more scale and diversity — different domains,
  languages, document counts, and claim structures.

## 🗺️ Roadmap / ideas for extension

- [ ] **Contradiction-only detector** — a lighter pre-generation check that flags cross-document conflicts *before*
      the model ever answers.
- [ ] **Synthetic hallucination injection** — systematically generate documents with known temporal/factual traps
      to build a proper benchmark dataset instead of hand-written cases.
- [ ] **Streaming mode** — run the judge incrementally as the generator streams tokens, to catch a contradiction the
      moment it appears.
- [ ] Swap the LLM judge for a smaller fine-tuned classifier once enough labeled data exists.

Contributions and issues welcome — especially additional test cases that break the current approach.

## 📄 License

MIT — see [LICENSE](LICENSE).

---

<div align="center">
<sub>Companion project to <em>"Perfect Retrieval, Wrong Answer: The Hidden Hallucination Layer Nobody Talks About"</em></sub>
</div>
