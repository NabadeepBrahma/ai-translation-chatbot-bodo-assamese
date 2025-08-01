# 🤖 AI-Powered Offline Translation Chatbot
### English to Bodo and Assamese Translator

This is an AI-powered **offline chatbot** that translates text from **English to Assamese and Bodo** using a custom-built **sequence-to-sequence (Seq2Seq)** neural machine translation (NMT) model implemented in **PyTorch**. It features a clean interface and performs translations entirely **without internet**, making it lightweight and privacy-friendly.

> 🎓 Developed as a major project under the B.Tech (CSE) curriculum.

---

## 🎯 Objectives

- Build a fully **offline translation chatbot**
- Support translation from **English to Assamese** and **English to Bodo**
- Use a custom **encoder-decoder architecture with attention**
- Avoid reliance on external APIs or cloud services

---

## 🚀 Features

- 💬 Chatbot-style user interaction
- 🧠 Custom GRU-based NMT model with Attention mechanism
- 🌐 Translates into both Assamese and Bodo
- 📥 Runs fully offline — no internet needed
- 📊 BLEU score evaluation on test sets
- 📁 Dataset included (in zipped format)

---

## 🧠 Model Architecture

- **Encoder**: Bidirectional GRU
- **Attention**: Helps decoder focus on relevant words in input
- **Decoder**: Unidirectional GRU
- **Loss**: CrossEntropyLoss (ignoring `<PAD>` tokens)
- **Evaluation**: BLEU score (via NLTK)

---

## 📁 Dataset

- Format: Parallel CSV files (`eng`, `asm`, `bodo`)
- Source: Custom-created + publicly available sentence pairs
- Provided in the `data/` folder as a ZIP archive

> 📦 No need to download separately. It's included in the repo.

---

## ⚙️ Technologies Used

- 🐍 Python 3.x
- 🔥 PyTorch
- 📊 Matplotlib
- 📜 NLTK (BLEU Score)
- 🧪 scikit-learn (train/test split)
- 📦 pandas, tqdm

---

## 📂 Project Structure

```bash
.
├── app.py                 # Main chatbot runner
├── data/
│   └── eng_asm_bodo.zip   # Dataset (CSV)
├── models/                # (Optional) Place trained models here
├── src/
│   ├── model.py           # Seq2Seq with attention
│   ├── train.py           # Training script
│   └── evaluate.py        # BLEU and validation
├── README.md
└── requirements.txt

## 👨‍💻 Author

**Nabadeep Brahma**  
B.Tech, Computer Science & Engineering  
Major Project, 2025
