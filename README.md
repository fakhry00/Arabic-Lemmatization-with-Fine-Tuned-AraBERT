# Arabic-Lemmatization-with-Fine-Tuned-AraBERT


This project implements a deep learning pipeline for **Arabic lemmatisation** using a fine-tuned [`AraBERT`](https://huggingface.co/aubmindlab/bert-base-arabertv02) model. It combines rule-based morphological analysis with contextual language modelling for high-accuracy lemmatisation of Modern Standard Arabic (MSA) text.



## 📚 Overview

Lemmatisation is the process of reducing a word to its base or dictionary form (its *lemma*). In Arabic, this is especially challenging due to:

- Rich and complex morphology
- Prefixes, suffixes, and clitics
- Ambiguity in root/lemma resolution

This project uses:
- **Annotated data** (MSA words and their lemmas)
- A **morphological lexicon** mapping each word to possible lemmas
- **AraBERT** (v2) for deep contextual understanding
- PyTorch and HuggingFace Transformers for training



## 🔧 Features

- XML and Word List (`.txt`) parser for raw and annotated data
- Morphological lexicon builder (`word → candidate lemmas`)
- Custom dataset class for lemmatisation with binary masks
- Collate function to pad input sequences and lemma candidates
- Fine-tuning script for token classification using AraBERT
- Evaluation using token-level accuracy and per-lemma analysis
- Inference function for sentence-level lemma prediction



## 🗃️ Dataset Structure

You must provide a dataset in one of the following formats:

### 1. Annotated Excel
| Surah_Num | AYA_Num | Word         | Lemma     |
|-----------|---------|--------------|-----------|
| 1         | 1       | بِاسْمِ      | اسم       |
| 1         | 1       | اللَّهِ      | اللَّه     |

### 2. Annotated XML + Word List
- `NEMLAR.xml` – Arabic sentences with `ArabicLexical` annotations
- `NEMLAR-WL.txt` – Raw sentence data



## 📁 Project Structure

```

arabic-lemmatizer/
│
├── data/
│   ├── NEMLAR.xml
│   ├── NEMLAR-WL.txt
│   └── example.xlsx
│
├── model/
│   └── arabert-lemmatizer-final/       # Trained model saved here
│
├── arabic\_lemmatizer.py                # Main script for training + eval
├── utils.py                            # Data reading, tokenization, alignment
├── test\_predict.py                     # Inference script on new Excel data
├── requirements.txt
└── README.md

````



## 🚀 Quickstart

### 1. Install dependencies

```bash
pip install -r requirements.txt
````

### 2. Prepare dataset

Place your annotated Excel or XML+TXT files inside `data/`.

### 3. Fine-tune AraBERT

```bash
python arabic_lemmatizer.py
```

### 4. Predict on the new text

```bash
python test_predict.py --input data/new_test.xlsx
```



## 🧠 Model Architecture

* **Backbone**: [`aubmindlab/bert-base-arabertv02`](https://huggingface.co/aubmindlab/bert-base-arabertv02)
* **Classification Head**: Predicts lemma index from vocabulary
* **Input**: Arabic words per sentence
* **Output**: Aligned lemma tokens



## 🧪 Evaluation Metrics

* **Token-level Accuracy**
* **Sentence-level Exact Match**
* **Confusion analysis** for ambiguous lemmas
* **Support for OOV detection**



## ✅ Example Output

| Word      | Gold Lemma | Predicted Lemma |
| --------- | ---------- | --------------- |
| الْحَمْدُ | حَمْد      | حَمْد           |
| لِلَّهِ   | اللَّه     | اللَّه          |
| رَبِّ     | رَبّ       | رَبّ            |



## 📈 Expected Results

* Token-level lemmatization accuracy ≥ **95%** on NEMLAR or Quran test sets
* High generalisation on unseen words due to BERT embeddings + lexicon masking



## 🤖 Pretrained Model

After training, you can load the model like this:

```python
from transformers import AutoTokenizer, AutoModelForTokenClassification

model = AutoModelForTokenClassification.from_pretrained("model/arabert-lemmatizer-final")
tokenizer = AutoTokenizer.from_pretrained("aubmindlab/bert-base-arabertv02")
```



## 🙏 Acknowledgements

* [AUB Mind Lab](https://huggingface.co/aubmindlab) for AraBERT
* NEMLAR Project for annotated Arabic resources
* HuggingFace Transformers for BERT fine-tuning pipeline

```


Would you like me to package this `README.md` as a downloadable file? Or generate a `requirements.txt` for the environment too?
```
