📌 Project Overview

The LSTM Sentiment Analyzer uses RNN techniques to understand and classify human language.
It is designed to analyze user input and return sentiment in real-time.
📂 Project Structure

lstm-sentiment-analyzer/
│
├── app.py # Streamlit application
├── model.keras # Trained LSTM model
├── tokenizer.pkl # Saved tokenizer
├── requirements.txt # Dependencies
└── README.md # Project documentation

🚀 LSTM Sentiment Analyzer

This project predicts the sentiment of a given text using a Deep Learning model (LSTM - Long Short-Term Memory).
It classifies text into Positive 😊 or Negative 😡 categories.

Tech Stack
Python 
TensorFlow / Keras 
NumPy

Features
 Sentiment classification (Positive / Negative)
 Deep Learning model using LSTM (RNN)
 Real-time text prediction
 Easy deployment with Streamlit
Saved model and tokenizer for reuse

Model Architecture
Embedding Layer → Converts words into dense vectors
LSTM Layer → Captures sequence and context
Dense Layer → Learns patterns
Sigmoid Output → Binary classification


