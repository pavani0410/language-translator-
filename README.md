Language Translator (Kannada ↔ English)

This project implements a Neural Machine Translation (NMT) system for translating between Kannada and English using a Sequence-to-Sequence (Seq2Seq) deep learning architecture. The model is built using an Encoder–Decoder framework with an attention mechanism to improve contextual understanding and translation accuracy.

Project Overview

The goal of this project is to develop a bilingual translation system capable of handling Kannada and English sentence pairs. The system performs text preprocessing, tokenization, model training, and inference for translation tasks.

The dataset required for training is provided in data.json.

Dataset

The dataset can be downloaded from:

data.json


The file should contain paired sentences in JSON format, for example:

[
  {
    "english": "How are you?",
    "kannada": "ನೀವು ಹೇಗಿದ್ದೀರಿ?"
  }
]


Each entry must contain corresponding English and Kannada sentence pairs.

Model Architecture

The translation system is based on:

Encoder: LSTM-based network that processes the input sentence

Decoder: LSTM-based network that generates the translated sentence

Attention Mechanism: Improves performance on longer sentences by focusing on relevant encoder outputs

Embedding Layer: Converts tokens into dense vector representations

Softmax Layer: Produces probability distribution over vocabulary

Installation

Clone the repository:

git clone https://github.com/yourusername/language-translator.git
cd language-translator


Install required dependencies:

pip install -r requirements.txt

Usage

Ensure data.json is placed in the project directory.

Open the notebook or run the training script:

jupyter notebook


or

python train.py


After training, use the inference section to translate new sentences.

Project Structure
├── data.json
├── code.ipynb
├── train.py (if applicable)
├── model/
└── README.md

Future Work

Implementation using Transformer architecture

Integration of pretrained embeddings

Expansion of training dataset

Deployment as a web application

REST API integration for real-time translation
