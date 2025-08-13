# the ABSA Vietnamese Sentiment Analysis project


## 📌 Introduction
This project implements **Aspect-Based Sentiment Analysis (ABSA)** for Vietnamese-language product reviews, with a focus on the **beauty product** domain.  
ABSA is a fine-grained sentiment analysis approach that identifies specific aspects mentioned in a review and determines the sentiment polarity (positive, negative, neutral) expressed toward each aspect.

The project uses transformer-based NLP models (e.g., BERT, PhoBERT) and leverages publicly available Vietnamese ABSA datasets, such as the **Aspect-based Sentiment Analysis for Vietnamese Reviews about Beauty Products**.

---

## 🚀 Features
- Detects **aspects** (e.g., packaging, price, quality) in Vietnamese beauty product reviews.
- Classifies **sentiment polarity** for each aspect (Positive, Negative, Neutral).
- Supports **pre-trained transformer models** such as PhoBERT and multilingual BERT.
- Includes **training** and **evaluation** scripts.
- Pre-trained model loading for quick inference.

---

## 📊 Dataset
### Source
- [Aspect-based Sentiment Analysis for Vietnamese Reviews about Beauty Products on E-commerce Websites](https://github.com/linh222/Aspect-based-Sentiment-Analysis-for-Vietnamese-Reviews-about-Beauty-Product-on-E-commerce-Websites)

### Properties
- **Language:** Vietnamese  
- **Domain:** Beauty products  
- **Annotations:** Aspect terms/categories with corresponding sentiment polarity  
- **Examples:**
  - "Giá cả hợp lý" → Aspect: *Price*, Sentiment: *Positive*
  - "Bao bì xấu" → Aspect: *Packaging*, Sentiment: *Negative*

---

## 🔍 Methodology
1. **Data Preprocessing**
   - Tokenization using `transformers`.
   - Label encoding for aspects and sentiment polarities.
2. **Model Training**
   - Fine-tuning a transformer model (e.g., PhoBERT, mBERT).
   - Multi-class classification for sentiment prediction.
3. **Evaluation**
   - Metrics: Accuracy, Precision, Recall, F1-score.
4. **Inference**
   - Load the trained model and predict aspect-level sentiment for new Vietnamese reviews.

---

## ⚙ Installation

### Prerequisites
- Python 3.10+
- PyTorch
- HuggingFace Transformers
- Scikit-learn

### Install dependencies
```bash
pip install -r requirements.txt
