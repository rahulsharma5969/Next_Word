# Next Word Prediction with LSTM

A Streamlit application that predicts the next word in a text sequence using an LSTM-based neural network trained on Shakespeare's *Hamlet*.

## Features

- Interactive Streamlit web interface
- LSTM sequence prediction
- Pretrained model and tokenizer included
- Training experiments with early stopping
- Uses the text of *Hamlet* as the training corpus

## Project Structure

- `app.py` - Streamlit application and prediction logic
- `experiemnts.ipynb` - Data preparation, model training, evaluation, and experiments
- `hamlet.txt` - Text corpus used for training
- `next_word_lstm.h5` - Trained LSTM model used by the application
- `next_word_lstm_model_with_early_stopping.h5` - Model trained with early stopping
- `tokenizer.pickle` - Fitted tokenizer vocabulary
- `requirements.txt` - Python dependencies

## Installation

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
pip install -r requirements.txt
```

## Run the Application

From the project directory, run:

```powershell
streamlit run app.py
```

Then open the local URL displayed by Streamlit. Enter a word sequence, such as `To be or not to`, and select **Predict Next Word**.

## Model Overview

The training notebook:

1. Reads and preprocesses the *Hamlet* text.
2. Converts words into integer sequences with a Keras tokenizer.
3. Creates overlapping input sequences for next-word prediction.
4. Trains an embedding and LSTM neural network with a softmax output layer.
5. Uses early stopping to reduce overfitting and restore the best model weights.

The Streamlit application retrieves the required sequence length from the trained model, pads the input, and predicts the most likely next word.

## Requirements

- Python 3.9 or 3.10 is recommended for TensorFlow 2.15 compatibility
- TensorFlow
- NumPy
- Streamlit

## Training

Open `experiemnts.ipynb` in Jupyter and run the cells to reproduce data preparation, training, evaluation, and model export.
