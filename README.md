# 🚗 **CarValueAI: Intelligent Car Price Prediction Web App**

CarValueAI is a powerful **machine learning web application** that predicts the **selling price of used cars** based on multiple features like price, kilometers driven, fuel type, seller type, transmission, ownership, and car age.  
Built with **Streamlit** and powered by a **Random Forest Regressor**, it provides **real-time, accurate, and interactive** price predictions with a simple and elegant user interface.

---

## 🌐 **Live Demo**
👉 [**CarValueAI**](https://car-value-ai.streamlit.app/)  

Experience instant car price predictions right in your browser — no installation required!

---

## ✨ **Features**

- ✅ **Accurate Predictions** — Uses a trained Random Forest Regression model  
- ✅ **Interactive Interface** — Built with Streamlit for simplicity and responsiveness  
- ✅ **Dynamic Input Handling** — Accepts multiple car parameters (fuel type, seller type, etc.)  
- ✅ **Instant Results** — Real-time price estimation with a single click  
- ✅ **Lightweight Deployment** — Works on both local and cloud environments  

---

## 🧰 **Tech Stack**

| Component | Technology |
|------------|-------------|
| **Frontend** | Streamlit |
| **Backend / ML** | Scikit-learn |
| **Data Handling** | Pandas, NumPy |
| **Model** | Random Forest Regressor |
| **Language** | Python |

---

## Run locally

From the repository root, use an isolated Python environment:

```sh
python -m venv .venv
# Activate .venv for your shell before the following commands.
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Keep `car_price_model.pkl` and the three `le_*.pkl` encoders beside `app.py`.
They are required for inference; do not delete them as generated clutter.
Only load model files from a trusted source. The current requirements are
unpinned, so model/scikit-learn compatibility must be checked in the chosen
environment; no dependency upgrade is implied by these instructions.

Training is in `CarValueAI.ipynb` with `car.csv`. Notebook plotting also uses
Matplotlib and Seaborn, which are not listed in the runtime requirements.
Model outputs are estimates in lakhs, not validated market valuations.
