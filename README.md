# Graph Neural Networks for Text Classification - Project Files

## 📁 Repository Structure

This repository contains implementations of three Graph Neural Network architectures (TextGCN, TextGAT, TextSAGE) for text classification on the 20 Newsgroups dataset.

---

## 🎯 Main Notebook (Primary Implementation)

### **`UDA_FinalProject_Saqib.ipynb`** ⭐

**This is the primary notebook for review and execution.**

- **Hardware:** CPU (local execution)
- **Model:** TextGCN
- **Accuracy:** 72.30%
- **Status:** Complete implementation with all analysis

**Important:** All results, visualizations, and analyses described in the project report are based on this notebook:
1. ✅ **Confusion Matrix** (CELL 18)
2. ✅ **Per-Class Analysis** (CELL 19)
3. ✅ **t-SNE Embedding Visualization** (CELL 20)
4. ✅ **Baseline Comparisons** (CELL 21)
5. ✅ **Final Summary** (CELL 22)

**To run:** Simply execute all cells sequentially. The notebook is self-contained and includes automatic dataset download, preprocessing, training, and comprehensive evaluation.

---

## 🖥️ GPU Runs (Reference Only)

The `collab_runs/` folder contains three additional notebooks demonstrating GPU execution results. **These are for reference only—do not execute these notebooks.**

### Model Performance Summary

| Model Type | Vocabulary | Doc-Word | Doc-Doc | Word-Word | Epochs | Early Stop | Hardware | Accuracy   | File Name |
|------------|------------|----------|---------|-----------|--------|------------|----------|------------|-----------|
| **TextGCN** | 5000 | Enabled | Enabled | Disabled | 200 | 15 | **CPU** | **72.30%** | `UDA_FinalProject_Saqib.ipynb` |
| **TextGCN** | 5000 | Enabled | Enabled | Disabled | 200 | 15 | L4 GPU | **72.47%** | `UDA_FinalProject_Saqib_TextGCN.ipynb` |
| **TextGAT** | 5000 | Enabled | Enabled | Disabled | 200 | 15 | L4 GPU | **72.40%** | `UDA_FinalProject_Saqib_TextGAT.ipynb` |
| **TextSAGE** | 5000 | Enabled | Enabled | Disabled | 200 | 15 | L4 GPU | **70.62%** | `UDA_FinalProject_Saqib_TextSAGE.ipynb` |

### GPU Notebooks Location
```
collab_runs/
├── UDA_FinalProject_Saqib_TextGCN.ipynb   (L4 GPU - 72.47%)
├── UDA_FinalProject_Saqib_TextGAT.ipynb   (L4 GPU - 72.40%)
└── UDA_FinalProject_Saqib_TextSAGE.ipynb  (L4 GPU - 70.62%)
```

**⚠️ Important Notes:**
- These notebooks are **for reference only** to show GPU execution results
- **Do NOT attempt to run TextGAT and TextSAGE locally** - they require significant GPU memory and will throw `OutOfMemoryError` on CPU/consumer GPUs
- TextGAT and TextSAGE were tested exclusively on **Google Colab L4 GPU** due to memory constraints
- The GPU runs demonstrate minimal performance difference vs CPU for TextGCN (72.47% vs 72.30%), validating the CPU implementation

---

## 🚀 Quick Start

### Prerequisites
```bash
pip install torch torch-geometric sentence-transformers scikit-learn pandas numpy matplotlib seaborn
```

### Running the Main Notebook

1. **Open:** `UDA_FinalProject_Saqib.ipynb`
2. **Execute:** Run all cells sequentially (Runtime → Run all)
3. **Time:** ~3-5 minutes on modern CPU
4. **Output:** Complete training, evaluation, and visualizations

---

## 📊 Key Results (CPU Run - Main Notebook)

### Model Performance
- **Test Accuracy:** 72.30%
- **Macro F1:** 0.7082
- **Weighted F1:** 0.7208

### Baseline Comparison
- **Best Baseline (Naive Bayes):** 67.92%
- **Improvement:** +4.38 percentage points (+6.45% relative)

### Dataset Statistics
- **Documents:** 17,812 (after filtering)
- **Classes:** 20 newsgroup categories
- **Split:** 9,640 train / 1,071 val / 7,101 test
- **Vocabulary:** 5,000 words
- **Graph:** 22,812 nodes, 1.92M edges

---

## 🔧 Technical Details

### Graph Construction
- **Doc-Word Edges:** Enabled (TF-IDF weighted)
- **Doc-Doc Edges:** Enabled (cosine similarity >0.5)
- **Word-Word Edges:** Disabled (PMI-based, degraded performance)

### Model Architecture
- **Type:** 2-layer spectral graph convolution (TextGCN)
- **Hidden Dimension:** 200
- **Parameters:** 81,020
- **Features:** 384D SentenceTransformer embeddings (all-MiniLM-L6-v2)

### Training Configuration
- **Optimizer:** Adam (lr=0.02)
- **Epochs:** 120 (CPU) / 200 (GPU)
- **Early Stopping:** Patience = 10 (CPU) / 15 (GPU)
- **Best Model:** Saved at lowest validation loss

---

## 📝 Report Correspondence

All visualizations and analyses in the project report correspond to:
- **Main Notebook:** `UDA_FinalProject_Saqib.ipynb` (CPU run, 72.29% accuracy)
- **CELL 18:** Confusion Matrix showing performance patterns
- **CELL 19:** Per-Class Analysis revealing F1 scores (0.26-0.93 range)
- **CELL 20:** t-SNE visualization of learned embeddings
- **CELL 21:** Baseline comparisons (4 traditional ML models)

---

## ⚠️ Memory Requirements

### CPU (Local Execution)
- **TextGCN:** ✅ Works (requires ~4-8GB RAM)
- **TextGAT:** ❌ OutOfMemoryError
- **TextSAGE:** ❌ OutOfMemoryError

### GPU (Google Colab L4)
- **All Models:** ✅ Works (requires ~15-20GB GPU memory)

**Recommendation:** Use the main CPU notebook (`UDA_FinalProject_Saqib.ipynb`) for complete analysis. GPU notebooks are provided only to demonstrate multi-architecture comparison.

---

## 📖 Citation

If using this implementation, please cite:
```bibtex
@misc{saqib2025textgcn,
  title={Graph Neural Networks for Text Classification: A Comparative Implementation},
  author={Saqib, Adnan},
  year={2025},
  institution={Imperial College London},
  course={MATH70103: Unstructured Data Analysis}
}
```

---

## 📧 Contact

**Author:** Mohammed Saqib  
**Program:** MSc Machine Learning and Data Science  
**Institution:** Imperial College London  
**Course:** MATH70103 - Unstructured Data Analysis (2024-2025)

---

## 📄 License

This project is submitted as part of MSc coursework at Imperial College London.