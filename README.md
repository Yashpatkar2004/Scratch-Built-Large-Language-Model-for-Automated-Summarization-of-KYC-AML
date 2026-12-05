# Scratch-Built LLM for Automated KYC/AML Compliance Summarization

![Status](https://img.shields.io/badge/Status-Active_Development-yellow)
![Institution](https://img.shields.io/badge/IIT-Gandhinagar-blue)
![Framework](https://img.shields.io/badge/PyTorch-20--50M_Params-red)

A domain-specific, **scratch-built decoder-only Large Language Model (20–50M parameters)** designed to automate the summarization of Indian regulatory circulars—specifically Reserve Bank of India (RBI) and Securities and Exchange Board of India (SEBI) Know Your Customer (KYC) and Anti-Money Laundering (AML) compliance documents[cite: 57].

---

## 📌 Project Overview

Indian Fintech companies (e.g., Paytm, Razorpay) face steep operational overhead and regulatory penalty risks when manually parsing dense RBI and SEBI circulars[cite: 57]. General-purpose pre-trained LLMs often struggle with Indian legal terminology, nested clauses, and regulatory tables[cite: 57].

This project—aligned with the **GIFT International FinTech Institute (IFI)** mission—builds a lightweight, domain-tailored transformer from scratch in PyTorch to generate concise **50–100 word compliance summaries** with real-time PDF ingestion[cite: 57, 58].

---

## 🎯 Objectives & Target Benchmarks

* **Model Scale:** 20–50M parameters (6-layer decoder-only transformer) trained from scratch[cite: 57, 58].
* **Output Format:** Concise, actionable 50–100 word summaries of regulatory clauses[cite: 57].
* **Evaluation Target:** Achieve a **ROUGE-L score of ~0.70**, benchmarked against `T5-small`[cite: 57, 58].
* **Deliverable:** An interactive **Streamlit web application** for uploading RBI/SEBI PDF circulars and generating real-time compliance summaries[cite: 57, 58].

---

## 📊 Dataset Construction Pipeline

The training corpus combines **~2,700–3,700 document-summary pairs** split **80% Train / 10% Validation / 10% Test**[cite: 58]:

| Data Source | Volume | Extraction & Annotation Method |
| :--- | :--- | :--- |
| **RBI KYC/AML Master Directions** | ~2,000–3,000 paragraphs (from 20–30 PDFs) | Extracted via `pdfplumber` from `rbi.org.in` circulars |
| **Gold-Standard Manual Summaries** | ~100 pairs | Human-curated summaries of high-impact regulatory clauses |
| **Synthetic Supervision** | ~1,900–2,900 pairs | Generated via `T5-small` with manual quality verification |
| **Financial PhraseBank** | ~500 pairs | Filtered for financial and regulatory domain relevance |
| **BillSum** | ~200 pairs | Filtered for legal/compliance text structures[cite: 58, 59] |

### Example Input / Target Output
* **Input:** *"Banks shall verify customer identity using Aadhaar or PAN as per Section 16 of PML Act, 2002..."*[cite: 58]
* **Summary:** *"Banks must verify customers via Aadhaar/PAN per PML Act."*[cite: 58]

---

## 🏗️ Model Architecture & Tech Stack

* **Architecture:** 6-layer Decoder-Only Transformer (~20–50M parameters) built from scratch in **PyTorch**, featuring a custom **Byte-Pair Encoding (BPE)** tokenizer and specialized attention handling for regulatory terms and tabular structures[cite: 58].
* **Core Libraries:** `Python`, `PyTorch`, `pdfplumber`, `transformers` (synthetic data generation), `rouge-score`, `Streamlit`[cite: 58, 59].
* **Compute:** IIT Gandhinagar GPU cluster / Google Colab[cite: 58, 59].

---

## 🗺️ Roadmap & Milestones (12 Weeks)

- [ ] **Weeks 1–2:** Collect RBI KYC/AML circulars, parse paragraphs with `pdfplumber`, and author 100 gold-standard summaries[cite: 58].
- [ ] **Week 3:** Generate synthetic `T5-small` summaries and integrate Financial PhraseBank & BillSum subsets[cite: 58].
- [ ] **Weeks 4–6:** Train custom BPE tokenizer, implement 6-layer decoder-only transformer in PyTorch, and initiate training[cite: 58].
- [ ] **Weeks 7–8:** Complete model training and benchmark ROUGE-L performance against `T5-small`[cite: 58].
- [ ] **Weeks 9–10:** Build and test the Streamlit PDF summarization interface[cite: 58].
- [ ] **Weeks 11–12:** Finalize prototype, error analysis, and project report[cite: 58].

---

## 📂 Planned Repository Structure

```text
kyc-aml-scratch-llm/
├── README.md
├── docs/
│   └── Project_Proposal.pdf       # Formal BTech project proposal
├── data/
│   ├── extract_rbi_pdfs.py        # pdfplumber parser for RBI Master Directions
│   └── build_dataset.py           # Synthetic generation & 80/10/10 train/val/test split
├── model/
│   ├── tokenizer.py               # Custom domain BPE tokenizer
│   ├── transformer.py             # 6-layer PyTorch decoder-only model
│   └── train.py                   # Training loop & ROUGE-L evaluation
├── app.py                         # Streamlit real-time PDF summarization demo
└── requirements.txt
```

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/kyc-aml-scratch-llm.git
cd kyc-aml-scratch-llm

# 2. Install dependencies
pip install torch pdfplumber transformers datasets rouge-score streamlit

# 3. Extract RBI paragraphs & build dataset splits
python data/extract_rbi_pdfs.py
python data/build_dataset.py

# 4. Launch the Streamlit prototype
streamlit run app.py
```

---

## 👥 Team & Supervision

**BTech Computer Science & Engineering, Indian Institute of Technology Gandhinagar**[cite: 57]

* **Yash Patkar** (`22110296`) — Dataset curation, RBI PDF extraction, manual/synthetic summary pipeline[cite: 57, 58]
* **Praveen Rathod** (`22110206`) — Custom BPE tokenizer, PyTorch transformer architecture, ROUGE-L evaluation, and Streamlit app[cite: 57, 58]
* **Supervisor:** Prof. K. Chelvakumar[cite: 57]
