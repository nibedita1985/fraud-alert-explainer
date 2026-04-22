# Fraud Alert Explainer

> A Gen AI system that generates investigator-ready explanations for flagged credit card transactions. Combines classical ML detection with LLM-based reasoning over fraud policies.

[![Python](https://img.shields.io/badge/Python-3.10-blue)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-0.3-green)](https://langchain.com)
[![LLM](https://img.shields.io/badge/LLM-LLaMA_3.1_8B_via_Groq-orange)]()
[![Vector_Store](https://img.shields.io/badge/Vector_Store-FAISS-red)]()

---

## Problem

Classical ML fraud detection models (XGBoost, gradient boosting) produce high-accuracy predictions on tabular transaction data, but their outputs are not suitable for non-technical stakeholders. SHAP values and feature importances are hard for investigators, dispute analysts, and cardholders to understand.

**This project explores the complementary role of LLMs in fraud operations: classical ML decides if a transaction is suspicious; the LLM explains why, citing internal policies.**

---

## Architecture

```
┌─────────────────────────────────┐
│  Flagged Transaction (JSON)     │
│  - amount, merchant, geography  │
│  - rules triggered, score       │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  RAG over Fraud Policy Documents│
│  - Transaction monitoring rules │
│  - Fraud typology reference     │
│  - Investigator handbook        │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  Structured Prompt + LLaMA 3.1  │
│  (temperature=0 for compliance) │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  Professional 5-Section Report  │
│  1. Summary                     │
│  2. Rules Triggered             │
│  3. Behavioral Comparison       │
│  4. Fraud Typology              │
│  5. Recommended Action          │
└─────────────────────────────────┘
```

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` | Free, fast, strong MTEB scores |
| Vector Store | FAISS | Battle-tested, self-hosted, great for prototyping |
| LLM | LLaMA 3.1 8B (via Groq) | Fast inference, free tier, good instruction following |
| Orchestration | LangChain LCEL | Composable, modern chain syntax |
| Evaluation | Custom LLM-as-Judge | Avoided RAGAS due to dependency conflicts |

---

## Evaluation Results

Tested on 5 fraud scenarios covering different typologies:

| Transaction | Scenario | Faithfulness | Usefulness |
|---|---|---|---|
| TXN-00001 | Large unusual amount + high-risk country | 0.80 | 0.80 |
| TXN-00002 | Card testing attack | 0.50 | 0.80 |
| TXN-00003 | Impossible travel | 0.50 | 0.80 |
| TXN-00004 | Structured money laundering | 0.50 | 0.90 |
| TXN-00005 | Likely false positive (first travel) | 0.50 | 0.80 |
| **Average** | | **0.56** | **0.82** |

### Key Findings

- **High usefulness (0.82)** — output is consistently structured, professional, and actionable for investigators.
- **Moderate faithfulness (0.56)** — revealed subtle hallucinations where the LLM mixed rule descriptions between codes (e.g., swapping AMT-01 and AMT-02 definitions).
- **Systematic typology bias** — the system over-predicted Money Laundering (T-03) in 3 of 5 cases, likely due to uneven chunk density across typologies.
- **False-positive handling** — correctly recommended soft flag for the legitimate travel case, demonstrating appropriate restraint.

---

## 🔬 Fraud Scenarios Covered

The system handles five distinct fraud typologies:

- **T-01 Card Testing** — rapid small transactions (velocity rules)
- **T-02 Account Takeover** — credential compromise indicators
- **T-03 Cross-Border Money Laundering** — structured round-dollar transfers
- **T-04 Card-Not-Present Fraud** — online purchases with shipping mismatch
- **T-05 Lost/Stolen Card** — sudden concentrated spree patterns

---

## 💡 Design Decisions

### Why `temperature=0`?
Fraud investigation requires **deterministic output** for auditability. Investigators must get the same explanation for the same transaction every time. Regulators (OCC, FinCEN) require reproducible reasoning.

### Why structured 5-section output?
Investigators scan reports in seconds. Consistent structure trains the eye, enables downstream parsing (e.g., extracting the `Recommended Action` field programmatically), and reduces LLM hallucination by anchoring generation to predefined sections.

### Why custom LLM-as-judge instead of RAGAS?
RAGAS had dependency conflicts with modern LangChain and timed out on free-tier APIs. A custom judge with two metrics (faithfulness, usefulness) was more reliable and aligned to business value.

### Why not run the classifier and the LLM in one step?
Separation of concerns. Classical ML wins on structured detection; LLMs win on language. Keeping them separate lets each be evaluated and improved independently.

---

## 🔒 Production Considerations

This is a proof-of-concept. A production deployment would require:

- **Compliance:** self-hosted LLM (vLLM) or AWS Bedrock in a private VPC; public APIs would not pass bank security review
- **PII handling:** card numbers and personal data stripped or tokenized before LLM calls
- **Observability:** every LLM call logged with input hash, model version, and judge scores for 7+ year retention
- **Rule validation:** post-hoc regex validator to verify all cited rule codes exist in the policy corpus
- **Human-in-the-loop:** investigator ratings feed back into judge training and prompt iteration

---

## 🚧 Known Limitations

1. **Rule description blending** — the LLM occasionally mixes descriptions across similar rule codes
2. **Typology over-prediction bias** — T-03 over-represented in retrieval
3. **Small eval set** — 5 scenarios; production would require 50-100+ stratified cases
4. **Mock policies** — real card networks have far more complex rule hierarchies

---

## 📂 Repo Structure

```
fraud-alert-explainer/
├── README.md
├── fraud_alert_explainer.ipynb      # Main notebook
├── data/
│   ├── policy_1_transaction_monitoring.pdf
│   ├── policy_2_fraud_typologies.pdf
│   ├── policy_3_investigator_handbook.pdf
│   └── sample_flagged_transactions.json
├── eval_results.json                # Full evaluation scores
└── requirements.txt
```

---

## 🚀 Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Set your Groq API key
export GROQ_API_KEY="gsk_..."

# Open the notebook
jupyter notebook fraud_alert_explainer.ipynb
```

---

## 📝 Notes

- Policy documents are synthetic but modeled on real card network fraud detection practices
- Sample transactions are fictional
- Project built as a portfolio demonstration of Gen AI applied to fraud operations

---

## 👤 Author

**Nibedita** · [LinkedIn](https://linkedin.com/in/nibedita) · [GitHub](https://github.com/nibedita1985) · [Portfolio](https://nibedita1985.github.io)
