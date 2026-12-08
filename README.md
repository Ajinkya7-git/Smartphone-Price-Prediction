::: {align="center"}
# 📱 Smartphone Price Prediction

### Predict smartphone prices using Machine Learning and Multiple Linear Regression

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">`{=html}
`<img src="https://img.shields.io/badge/Machine%20Learning-Linear%20Regression-8A2BE2?style=for-the-badge" alt="Machine Learning">`{=html}
`<img src="https://img.shields.io/badge/Framework-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">`{=html}
`<img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" alt="Status">`{=html}
```{=html}
</p>
```
**An interactive machine learning application that estimates smartphone
prices in Indian Rupees (₹) based on hardware specifications and
brand.**

[Explore the
Repository](https://github.com/Ajinkya7-git/Smartphone-Price-Prediction)
· [Report an
Issue](https://github.com/Ajinkya7-git/Smartphone-Price-Prediction/issues)
:::

------------------------------------------------------------------------

## ✨ Project Overview

Smartphone prices depend on several factors, including brand, memory,
battery capacity, camera specifications and processing performance. This
project uses **Multiple Linear Regression** to learn the relationship
between smartphone specifications and their prices.

The project includes a machine learning workflow in Jupyter Notebook and
an interactive **Streamlit web application** where users can configure a
smartphone and receive an estimated price.

## 🚀 Key Features

-   📱 **Interactive phone builder** --- choose a brand and configure
    smartphone specifications.
-   🤖 **Price prediction** --- estimate a smartphone's price using a
    trained Multiple Linear Regression model.
-   💰 **INR formatting** --- display predicted prices in Indian Rupees
    with Indian-style digit grouping.
-   🏷️ **Price categories** --- classify predictions as Budget,
    Mid-range, Premium or Flagship.
-   📊 **Price contribution chart** --- visualize how feature
    contributions raise or lower the predicted price.
-   🔍 **Model interpretation** --- inspect the learned coefficient for
    each feature.
-   📈 **Exploratory data analysis** --- examine price distributions,
    brand-wise prices, correlations and feature relationships.

## 🧠 Machine Learning Workflow

The model development process follows these steps:

1.  **Data loading:** Load the smartphone pricing dataset using Pandas.
2.  **Data inspection:** Check dataset dimensions, duplicate records and
    missing values.
3.  **Exploratory data analysis:** Explore price distributions,
    brand-wise prices, correlations and relationships between
    specifications and price.
4.  **Preprocessing:** Remove the `phone_id` identifier and apply
    one-hot encoding to the `brand` column using `drop_first=True`.
5.  **Feature selection:** Use smartphone specifications and encoded
    brand columns as input features; use `price_inr` as the target.
6.  **Train-test split:** Split the dataset into 80% training data and
    20% testing data (`random_state=42`).
7.  **Model training:** Train a Scikit-learn `LinearRegression` model.
8.  **Evaluation:** Evaluate predictions using MSE, RMSE and R² score.
9.  **Model export:** Save the trained model as `model.joblib` using
    Joblib.
10. **Deployment interface:** Load the saved model in Streamlit to
    generate predictions from user-selected specifications.

## 📊 Model Performance

The following results were reproduced using the uploaded dataset and the
notebook's preprocessing, split and model-training workflow.

  Evaluation Metric                          Result
  -------------------------------- ----------------
  R² Score                               **97.17%**
  Root Mean Squared Error (RMSE)         **₹5,754**
  Mean Squared Error (MSE)           **33,104,965**

> **Note:** These are results from the 20% holdout test set with
> `random_state=42`. Actual performance may vary if the dataset or
> preprocessing changes.

## 🗂️ Dataset Description

The supplied dataset contains **500 smartphone records** and 12 columns.

  Feature             Description
  ------------------- ----------------------------------------------
  `phone_id`          Unique smartphone identifier
  `brand`             Smartphone brand
  `ram_gb`            RAM capacity in GB
  `storage_gb`        Internal storage in GB
  `battery_mah`       Battery capacity in mAh
  `screen_inches`     Screen size in inches
  `refresh_rate_hz`   Display refresh rate in Hz
  `rear_camera_mp`    Rear camera resolution in MP
  `front_camera_mp`   Front camera resolution in MP
  `antutu_score_k`    AnTuTu benchmark score (thousands)
  `has_5g`            5G support indicator (0 or 1)
  `price_inr`         Smartphone price in Indian Rupees --- target

**Brands represented:** Apple, OnePlus, Realme, Samsung, Vivo and
Xiaomi.

## 🛠️ Tech Stack

  Technology             Purpose
  ---------------------- -------------------------------------------------
  Python                 Core programming language
  Pandas & NumPy         Data manipulation and numerical operations
  Matplotlib & Seaborn   Exploratory data visualizations
  Scikit-learn           Model training, train-test split and evaluation
  Joblib                 Saving and loading the trained model
  Streamlit              Interactive web application
  Altair                 Interactive feature-contribution charts
  Jupyter Notebook       Model development and experimentation

## 📂 Project Structure

``` text
Smartphone-Price-Prediction/
│
├── app.py
│   └── Streamlit application
│
├── Multiple_Lineer_Regression.ipynb
│   └── Data analysis, preprocessing, model training and evaluation
│
├── smartphone_prices_mlr.csv
│   └── Smartphone dataset
│
├── model.joblib
│   └── Trained model (generated by running the notebook)
│
├── requirements.txt
│   └── Python dependencies
│
└── README.md
    └── Project documentation
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the repository

``` bash
git clone https://github.com/Ajinkya7-git/Smartphone-Price-Prediction.git
cd Smartphone-Price-Prediction
```

### 2. Create and activate a virtual environment (recommended)

``` bash
python -m venv venv
```

**Windows:**

``` bash
venv\Scripts\activate
```

**macOS / Linux:**

``` bash
source venv/bin/activate
```

### 3. Install dependencies

If the repository contains `requirements.txt`:

``` bash
pip install -r requirements.txt
```

Alternatively, install the packages used by the notebook and
application:

``` bash
pip install pandas numpy scikit-learn matplotlib seaborn streamlit altair joblib jupyter
```

### 4. Generate the trained model

The Streamlit application loads `model.joblib` from the project
directory. If it is not already present, open and run all cells in:

``` text
Multiple_Lineer_Regression.ipynb
```

The final notebook cell saves the trained model:

``` python
import joblib
joblib.dump(model, "model.joblib")
```

Make sure `model.joblib` is in the same directory as `app.py`.

### 5. Launch the application

``` bash
streamlit run app.py
```

Streamlit will provide a local URL in the terminal. Open it in your
browser to start predicting smartphone prices.

## 💻 Using the Application

1.  Open the Streamlit application.
2.  Select a smartphone brand.
3.  Configure RAM, storage, battery, screen size, refresh rate, camera
    specifications, AnTuTu score and 5G support.
4.  Click **Predict price**.
5.  Explore the predicted price, price category, selected specifications
    and price contribution chart.
6.  Open the **How the model thinks** tab to explore the model
    coefficients.

## 📉 Understanding the Visualizations

### Price Breakdown

The Prediction tab displays a diverging bar chart showing the
contribution of each selected feature to the predicted price.

-   🟢 Green bars represent positive contributions.
-   🔴 Red bars represent negative contributions.

The prediction is calculated from the model intercept plus the feature
contributions.

### Feature Coefficients

The **How the model thinks** tab displays the learned model
coefficients. Each coefficient represents the estimated change in price
for a one-unit increase in that feature, holding the other features
constant.

Brand coefficients are interpreted relative to **Apple**, which is the
baseline brand because one-hot encoding uses `drop_first=True`.

## 🏷️ Price Categories

The application groups predicted prices into four categories:

  Category       Predicted Price
  -------------- --------------------
  🟢 Budget      Below ₹15,000
  🔵 Mid-range   ₹15,000 -- ₹29,999
  🟣 Premium     ₹30,000 -- ₹59,999
  🟠 Flagship    ₹60,000 and above

## ⚠️ Important Notes & Limitations

-   The model is trained on the supplied dataset of 500 smartphone
    records. Its predictions depend on the coverage and quality of that
    data.
-   Multiple Linear Regression estimates relationships in the training
    data; it does not guarantee the actual market price of a smartphone.
-   Predictions for specifications outside the training data's range may
    be less reliable.
-   The application applies a display floor of **₹5,000** to predicted
    prices below that amount.
-   The displayed price categories are application-defined thresholds,
    not official smartphone market classifications.
-   Brand coefficients are relative to Apple, the baseline category.

## 🔮 Future Improvements

Potential enhancements for future versions include:

-   Experiment with Random Forest, Decision Tree and Gradient Boosting
    regression models.
-   Compare models using cross-validation and additional evaluation
    metrics.
-   Expand the dataset with more smartphone models and up-to-date market
    prices.
-   Add prediction intervals or uncertainty estimates.
-   Deploy the application online for public access.
-   Add automated tests and a reproducible model-training pipeline.

## 👨‍💻 Author

**Ajinkya Patil**

-   GitHub: [@Ajinkya7-git](https://github.com/Ajinkya7-git)
-   Project: [Smartphone Price
    Prediction](https://github.com/Ajinkya7-git/Smartphone-Price-Prediction)

------------------------------------------------------------------------

::: {align="center"}
### ⭐ If you find this project useful, consider giving it a star!

**Built with Python, Machine Learning & Streamlit.**
:::
