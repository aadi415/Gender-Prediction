# 💬 Hinglish Emotion Detection using NLP (BERT-based)

## 🎯 Objective
The goal of this project was to build an **NLP model** capable of identifying and classifying emotions from **Hinglish (Hindi-English code-mixed)** text — such as movie reviews, social media comments, and dialogues — using state-of-the-art Transformer models.

---

## 🧠 Project Overview
This project demonstrates a complete **end-to-end NLP pipeline** — from preprocessing Hinglish text to training a Transformer-based classifier for emotion detection.

The model classifies text into six major emotion categories:
> 😄 Happy | 😢 Sad | 😡 Angry | 😱 Fear | 😲 Surprise | 😐 Neutral

It leverages **BERT** fine-tuning to handle the complexity of Hinglish (code-switched) text, combining both English and Hindi in Roman script.

---

## ⚙️ Workflow

### 1. Data Collection
- Generated a **custom Hinglish dataset** with **50,000+ labeled records**.  
- Each record contains a Hinglish sentence and its corresponding emotion label.  
- Data combines **synthetic generation + real Hinglish dialogue samples** for variety and balance.

### 2. Data Preprocessing
- Removed punctuation, special characters, and emojis.  
- Normalized text and tokenized using **BERT Tokenizer**.  
- Encoded inputs and attention masks for Transformer compatibility.  
- Label-encoded emotion categories for supervised learning.

### 3. Model Development
- Implemented **BERT-based Transformer architecture** using **Hugging Face Transformers** and **PyTorch**.  
- Fine-tuned the model on the Hinglish dataset.  
- Used **Focal Loss** to handle emotion class imbalance.  
- Implemented attention visualization for interpretability.

### 4. Model Evaluation
- Metrics used: **Accuracy, Precision, Recall, F1-score**.  
- Generated a **confusion matrix** to evaluate performance across emotions.  
- Visualized class distribution and prediction quality.

### 5. Results
- Achieved **~90% accuracy** on the validation dataset.  
- Strong performance on mixed-language text and emotion nuances.  
- Effectively recognized subtle emotional context even in informal Hinglish phrases.

---

## 📊 Key Insights
- **Code-switching awareness:** BERT captured contextual meaning in Hinglish text effectively.  
- **Data augmentation** improved minority emotion class detection (e.g., *fear*, *surprise*).  
- **Focal Loss** reduced overfitting toward dominant classes (*happy*, *neutral*).  

---

## 🛠️ Tools & Libraries
| Tool / Library | Purpose |
|----------------|----------|
| **Python** | Core programming language |
| **Transformers (Hugging Face)** | BERT-based model for text classification |
| **PyTorch** | Deep learning framework for model training |
| **Scikit-learn** | Metrics, data preprocessing, and evaluation |
| **Pandas / NumPy** | Data manipulation and analysis |
| **Matplotlib / Seaborn** | Visualizations (emotion distribution, confusion matrix) |

---


## 📈 Visualizations
- **Emotion Distribution Plot** – Displays balanced class distribution after preprocessing.  
- **Confusion Matrix** – Evaluates emotion classification performance.  
- **Attention Heatmap (Optional)** – Shows BERT’s focus on emotionally charged words.

---

## 💡 Conclusion
This project highlights the power of **Transformer-based models** for **emotion detection in code-mixed text**.  
It demonstrates skills in:
- Text preprocessing for multilingual data  
- Fine-tuning BERT using PyTorch  
- Handling data imbalance with Focal Loss  
- Building interpretable, production-ready NLP pipelines  

The resulting model can be applied to **social media monitoring**, **chatbot emotion analysis**, and **customer feedback systems**.

---

## 🚀 Future Enhancements
- Extend model to multi-lingual (Hindi–English–Marathi) datasets.  
- Deploy a **Streamlit or FastAPI web app** for real-time emotion prediction.  
- Integrate visualization dashboards for live emotion tracking.  
- Experiment with **Llama-3 or RoBERTa** for improved performance.  
