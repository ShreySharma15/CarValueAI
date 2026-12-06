![CarValueAI original project banner](docs/assets/banner.svg)

# CarValueAI

Explore a used-car selling-price estimate from seven vehicle attributes using Streamlit and a saved random-forest model.

![Python](docs/assets/badges/python.svg) ![Streamlit](docs/assets/badges/streamlit.svg) ![scikit-learn](docs/assets/badges/scikitlearn.svg)

![Existing saved CarValueAI exploratory notebook chart](docs/assets/notebook-output.png)

*Extracted from an existing notebook output; not a newly executed model evaluation or application screenshot.*

## Prediction inputs

Present price in lakhs, kilometers driven, fuel type, seller type, transmission, owner count and car age form the inference feature vector. Saved encoders transform categorical values before the saved model predicts a selling price in lakhs. These are model estimates, not validated market valuations.

![CarValueAI source-based architecture](docs/assets/architecture.svg)

*Diagram reflects the current source, not proposed production infrastructure.*

## Training versus inference

`CarValueAI.ipynb` explores `car.csv`, creates `Car_Age` from the dataset's maximum year, encodes categories, uses a seeded 80/20 split and trains `RandomForestRegressor`. Saved artifacts support `app.py`; inference does not retrain. The age convention must be considered when supplying the app's age input. Historical notebook metrics/charts are not independently reproduced benchmark results.

## Run locally

```sh
python -m venv .venv
# Activate .venv for your shell.
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Keep trusted `car_price_model.pkl`, `le_fuel_type.pkl`, `le_seller_type.pkl` and `le_transmission.pkl` beside `app.py`. Pickle can execute code; only use artifacts from a trusted source. The existing unpinned requirements do not guarantee scikit-learn/model compatibility. Notebook plots additionally use Matplotlib/Seaborn. No model was deserialized or retrained for this refresh, and a new app screenshot was deferred rather than installing a model environment.


## Attribution and verification

Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
