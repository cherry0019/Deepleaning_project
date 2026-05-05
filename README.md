Fake News Detection using Bidirectional LSTM

Project Description:
This project detects whether a news article is Fake or Real using a deep learning model. 
A Bidirectional LSTM (BiLSTM) model was trained on labeled news datasets and deployed 
using a Streamlit web interface.

Requirements:
Python 3.10 or above
Required libraries are listed in requirements.txt

Steps to Run the Project:

1. Install Python.

2. Install required libraries:
   pip install -r requirements.txt

3. Navigate to the project folder in the terminal.

4. Run the web application using the command:
   python -m streamlit run app.py

5. Open the browser link shown in the terminal.

6. Enter news text and click "Analyze News" to see whether the news is Fake or Real.

Project Files:
app.py – Streamlit frontend application
fake_news_model.keras – trained deep learning model
tokenizer.pkl – tokenizer used for text preprocessing
fake_news_detection.ipynb – training notebook
requirements.txt – required Python libraries
README.txt – instructions to run the project
