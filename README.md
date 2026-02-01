# 🧠 LLM Classification – Kaggle Competition

## 📌 Overview
This project is a solution for a **Kaggle text classification competition** focused on identifying whether a given text is **AI-generated or human-written**.  
The approach uses **text preprocessing, tokenization, and an LSTM-based neural network** implemented with **TensorFlow/Keras**.

The notebook demonstrates the full machine learning workflow:
- Data loading
- Text preprocessing
- Model building
- Training & evaluation
- Submission file generation

---

## 📂 Project Structure
├── llm-classification.ipynb # Main training and inference notebook
├── submission.csv # Kaggle submission file
└── README.md # Project documentation


---

## 📊 Dataset
- **Source:** Kaggle competition dataset  
- **Files used:**
  - `train.csv` – labeled text data
  - `test.csv` – unlabeled test data
- **Target:** Binary classification (AI-generated vs human-written text)

> ⚠️ Dataset files are not included in this repository and must be downloaded separately from Kaggle.

---

## 🧪 Methodology

### 🔹 Preprocessing
- Text cleaning
- Tokenization using `Tokenizer`
- Padding sequences to uniform length

### 🔹 Model Architecture
- Embedding layer
- LSTM layer for sequence modeling
- Dense output layer with sigmoid activation

### 🔹 Training
- Loss function: Binary Crossentropy
- Optimizer: Adam
- Evaluation metric: Accuracy

---

## 📈 Results
- The trained model generates predictions on the test dataset.
- Predictions are formatted according to Kaggle’s submission requirements.

Example output:
id,label
0,0
1,1
2,0


---

---

## 📤 Submission
The final predictions are saved as:

submission.csv



This file is ready for direct upload to Kaggle.

---

## ▶️ Running the Notebook (Google Colab)

1. Upload the notebook to **Google Colab**
2. Upload the dataset files or mount Google Drive
3. Update file paths accordingly:
```python
train_df = pd.read_csv("train.csv")
test_df = pd.read_csv("test.csv")
