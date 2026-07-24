# 📰 GPT News Classification
This project is a news classification application built using a fine tuned GPT based Transformer model. Given a news headline or short news article the model predicts which category it belongs to.

The application classifies news into the following categories:

- World
- Sports
- Business
- Sci/Tech

The project also includes both a Streamlit web interface and a FastAPI backend for making predictions.

---

## Features
- Fine-tuned GPT model for news classification
- Streamlit web application
- FastAPI REST API
- Confidence score for each prediction
- Automatic CPU/GPU support
- Logging using Pythons logging module

---

## Project Structure
```text
├──GPT_News_Classification_Training.ipynb
├── streamlit_app.py
├── fastapi_app.py
├── logger.py
├── requirements.txt
├── Dockerfile.api
├── Dockerfile.streamlit
└── README.md
```

---

## Dataset
The model was trained on the **AG News** dataset which contains news articles from four categories:

- World
- Sports
- Business
- Sci/Tech

---

## Installation
Clone the repository.

```bash
git clone https://github.com/your-username/gpt-news-classification.git

cd gpt-news-classification
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate the virtual environment.

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install the required packages.

```bash
pip install -r requirements.txt
```

---

## Running the Streamlit App
```bash
streamlit run streamlit_app.py
```

Then open your browser and visit:

```text
http://localhost:8501
```

---

## Running the FastAPI Server
```bash
uvicorn fastapi_app:app --reload
```

API documentation will be available at:

```text
http://127.0.0.1:8000/docs
```

---

## Example
**Input**
```text
Apple announces a new AI powered iPhone.
```

**Prediction**
```text
Sci/Tech
```

---

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- Streamlit
- FastAPI
- Scikit-learn
- NumPy
- Pandas

---

## Note
I have not included the trained model (`gpt_model`) in this repository because of its size. The repository contains the complete training notebook, application code and deployment files used to build the project.

---

## Author
**Kshitij Kumar Bhanu**
