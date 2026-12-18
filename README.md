# Customer Churn Prediction

Run the Streamlit app locally on Windows.

## Requirements

- Python 3.11
- Git

## Run

```cmd
git clone https://github.com/srishsrujan/ANN_Classification_Churn.git
cd ANN_Classification_Churn
py -3.11 -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
streamlit run app.py
```

Open the local URL shown in the terminal (usually `http://localhost:8501`).
Keep `model.h5` and the encoder/scaler `.pkl` files in the project folder.