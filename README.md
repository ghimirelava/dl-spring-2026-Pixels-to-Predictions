# Pixels to Predictions: DL Vision Challenge

**Course:** Deep Learning Spring 2026  
**Competition:** Pixels to Predictions: DL Vision Challenge  
**Model:** HuggingFaceTB/SmolVLM-500M-Instruct  

---

## How to Reproduce

1. Go to [Kaggle](https://www.kaggle.com) and open a new notebook
2. Attach the **Pixels to Predictions** competition dataset
3. Upload `training_notebook_kaggle_final.ipynb`
4. Set accelerator to **GPU T4 x2** under Settings
5. Click **Save & Run All**
6. When complete, download `submission.csv` from the output panel
7. Submit to the competition

That's it. No manual steps between cells.

---

## What the Notebook Does

1. Installs dependencies
2. Downloads the competition data and model
3. Runs sanity checks before training
4. Fine-tunes SmolVLM-500M-Instruct with QLoRA for 2 epochs
5. Runs inference on the test set
6. Saves `submission.csv` to `/kaggle/working/`

---

## Key Settings

| Setting | Value |
|---|---|
| Base model | SmolVLM-500M-Instruct |
| Training data | Train + Val combined (4,157 examples) |
| Epochs | 2 |
| LoRA rank | 8 |
| LoRA targets | q, k, v, o projections |
| Trainable params | ~2.2M (under 5M limit) |
| Learning rate | 1e-4 |

---

## Files

- `training_notebook_kaggle_final.ipynb` — the full training and inference notebook
- `final_report.pdf` — project report
