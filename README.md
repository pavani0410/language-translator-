# Language Translator (Kannada ↔ English)

## Project Description

This project implements a Neural Machine Translation (NMT) system for translating between Kannada and English using a Sequence-to-Sequence (Seq2Seq) deep learning architecture.

The model is built using an Encoder–Decoder framework with an Attention mechanism to improve contextual understanding and translation accuracy.

---

## Project Overview

The objective of this project is to develop a bilingual translation system capable of handling Kannada and English sentence pairs.

The system performs:
- Text preprocessing  
- Tokenization  
- Sequence padding  
- Model training  
- Model evaluation  
- Inference for translation  

The dataset required for training is provided in `data.json`.

---

## Dataset

The dataset can be downloaded from:

`data.json`

The file should contain paired sentences in JSON format as shown below:

```json
[
  {
    "english": "How are you?",
    "kannada": "ನೀವು ಹೇಗಿದ್ದೀರಿ?"
  }
]
```

Each entry must contain corresponding English and Kannada sentence pairs.

---

## Model Architecture

The translation system consists of:

- Encoder: LSTM-based network that encodes the input sentence into context vectors  
- Decoder: LSTM-based network that generates the translated sentence  
- Attention Mechanism: Allows the decoder to focus on relevant encoder outputs  
- Embedding Layer: Converts tokens into dense vector representations  
- Softmax Output Layer: Produces probability distribution over the vocabulary  

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/language-translator.git
cd language-translator
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## Usage

1. Ensure `data.json` is placed in the project directory.
2. Open the notebook or run the training script:

```bash
jupyter notebook
```

or

```bash
python train.py
```

3. Train the model and use the inference section to translate new sentences.

---

## Project Structure

```
├── data.json
├── code.ipynb
├── train.py (if applicable)
├── model/
└── README.md
```

---

## Evaluation Metrics

- Training Loss  
- Validation Loss  
- Accuracy  
- BLEU Score (optional extension)  

---

## Future Improvements

- Implementation using Transformer architecture  
- Integration of pretrained word embeddings  
- Expansion of training dataset  
- Deployment as a web application  
- REST API integration for real-time translation  

---

## Author

Pavani Sharma
