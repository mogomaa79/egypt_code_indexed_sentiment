# Egyptian Arabic–English Code-Switched Sentiment (Colab/Kaggle Ready)

This branch is a **clean, minimal starter** for a publishable NLP project:
**Sentiment analysis for Egyptian Arabic–English code-switched social-media comments**.
It’s optimized for Colab/Kaggle and includes:
- A **single, ready-to-run notebook** with setup cells
- **Normalization for Arabizi & Arabic** noise
- A **strong baseline** using XLM-RoBERTa with Hugging Face `Trainer`
- **Reproducible training** (seeds), metrics, confusion matrix
- Optional **self-training** stage with pseudo-labeling
- Export: saved best model & ONNX (optional)

> Update the Colab badge link with your username/branch after you push.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/grad_proj/blob/BRANCH/notebooks/codeswitched_sentiment_egyptian.ipynb)

## Quickstart (local / Colab / Kaggle)
**Colab**
1. Open the notebook via the badge above (after updating it) or upload the `.ipynb` to Colab.
2. Runtime → Change runtime type → GPU (T4/A100).
3. Run all cells.

**Kaggle**
1. Create a new Notebook: Add this repo as a dataset or enable Internet.
2. Set accelerator: GPU.
3. Run all cells.

## Project layout
```
.
├─ notebooks/
│  └─ codeswitched_sentiment_egyptian.ipynb
├─ requirements.txt
├─ .gitignore
└─ LICENSE
```

## What to expect
- Baseline macro-F1 that’s competitive on short training.
- Clear ablations: normalization on/off, model choice (XLM-R vs AraBERT).
- An optional self-training phase you can run to squeeze extra gains.

## After pushing
1. Replace `USERNAME` and `BRANCH` in the Colab badge at the top with your GitHub username and the branch name.
2. (Optional) Add a small demo (Gradio) once you’re happy with results.

---

**Created:** 2025-08-30
