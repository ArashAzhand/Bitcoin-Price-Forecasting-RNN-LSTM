# Bitcoin Price Forecasting using RNN & LSTM

## Overview
This project implements two deep learning approaches — **Recurrent Neural Networks (RNN)** and **Long Short-Term Memory Networks (LSTM)** — to forecast Bitcoin closing prices. The goal is to compare their performance on the same dataset and highlight the advantages of LSTM for time series prediction.

---

## Dataset
- **Source**: Historical Bitcoin price data (from Yahoo Finance)
- **Features used**: 'Open', 'Close', 'High', 'Low'
- **Data range**: 2016-01-01 to 2025-08-07
- **Preprocessing**:
  - Normalized closing prices
  - Sliding window approach for sequence generation
  - Train-test split

---

##  Methods
- **RNN Model**:
  - Standard recurrent layers
  - Optimizer: Adam
  - Loss function: MSE
- **LSTM Model**:
  - LSTM layers for better long-term dependencies
  - Optimizer: Adam
  - Loss function: MSE

---

##  Results
Below are example prediction plots comparing RNN and LSTM:

### RNN Predictions
<img width="1186" height="626" alt="image" src="https://github.com/user-attachments/assets/84679e99-86af-40ad-ae75-1769718e2b78" />


### LSTM Predictions
<img width="1186" height="626" alt="image" src="https://github.com/user-attachments/assets/04badb6c-bddf-4817-ab9d-899723ce4ed3" />


**Observation**:  
LSTM consistently tracked the price trend more accurately and adapted better to sudden changes compared to RNN.


