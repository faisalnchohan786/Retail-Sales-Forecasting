# 🛒 Retail Sales Forecasting Using Time Series Analysis

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Time Series](https://img.shields.io/badge/Time-Series-success)
![Forecasting](https://img.shields.io/badge/Forecasting-SARIMA%20%7C%20Prophet%20%7C%20LSTM-blueviolet)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📖 Project Overview

This project presents an end-to-end retail sales forecasting solution using multiple time series forecasting techniques to predict future daily sales. The project evaluates and compares classical statistical forecasting models with modern machine learning and deep learning approaches to identify the most accurate forecasting solution.

The project demonstrates the complete forecasting lifecycle, including data preprocessing, exploratory data analysis, time series decomposition, feature engineering, model development, model evaluation, and comparative performance analysis.

---

# 🎯 Business Problem

Retail organisations rely on accurate sales forecasts to make informed operational and strategic decisions. Reliable forecasting helps businesses:

* Improve inventory planning
* Reduce stock shortages and overstocking
* Optimise supply chain operations
* Improve workforce scheduling
* Support financial planning and budgeting
* Improve sales planning and operational decision-making

---

# 📂 Dataset

This project uses the **Corporación Favorita Grocery Sales Forecasting** dataset, which contains historical retail sales together with additional business information including stores, holidays, oil prices and transactions.

### Dataset Files

* train.csv
* test.csv
* stores.csv
* transactions.csv
* holidays_events.csv
* oil.csv

---

# 📥 Dataset Source

This project is based on the **Corporación Favorita Grocery Sales Forecasting** dataset originally published on **Kaggle**.

**Original Dataset**

https://www.kaggle.com/competitions/favorita-grocery-sales-forecasting

For convenience and reproducibility, a compressed copy of the dataset is included in this repository as **data.zip**.

Users may either:

* Use the included **data.zip**, or
* Download the latest dataset directly from Kaggle using the link above.

---

# 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Plotly
* Statsmodels
* pmdarima
* Prophet (Meta)
* TensorFlow / Keras
* Scikit-learn
* SciPy

---

# 💡 Skills Demonstrated

* Time Series Forecasting
* Exploratory Data Analysis (EDA)
* Data Cleaning & Pre-processing
* Feature Engineering
* Statistical Modelling
* Deep Learning
* Forecast Accuracy Evaluation
* Business Analytics
* Data Visualisation
* Model Comparison
* Forecast Interpretation

---

# 🔄 Project Workflow

1. Data Loading and Initial Exploration
2. Data Cleaning and Pre-processing
3. Exploratory Data Analysis (EDA)
4. Time Series Analysis
5. SARIMA Forecasting
6. LSTM Forecasting
7. Prophet Forecasting
8. Advanced Prophet Forecasting with External Regressors
9. Forecast Evaluation
10. Model Comparison
11. Final Forecasting Summary

---

# 🤖 Forecasting Models

| Model                | Description                                                |
| -------------------- | ---------------------------------------------------------- |
| **SARIMA**           | Seasonal AutoRegressive Integrated Moving Average          |
| **Prophet**          | Additive forecasting model developed by Meta               |
| **Advanced Prophet** | Prophet enhanced using external regressors                 |
| **LSTM**             | Deep Learning model for sequential time series forecasting |

---

# 📊 Model Performance Summary

| **Item**                         | **Result**                                                                                |
| -------------------------------- | ----------------------------------------------------------------------------------------- |
| **Project**                      | Retail Sales Forecasting                                                                  |
| **Dataset**                      | Corporación Favorita Grocery Sales                                                        |
| **Forecasting Models Evaluated** | SARIMA, Prophet, Advanced Prophet, LSTM                                                   |
| **Evaluation Metrics**           | MAE, RMSE, MAPE, R²                                                                       |
| **Best Performing Model**        | **SARIMA**                                                                                |
| **Best MAE**                     | **62,419**                                                                                |
| **Best RMSE**                    | **82,397**                                                                                |
| **Best MAPE**                    | **7.32%**                                                                                 |
| **Recommended Model**            | **SARIMA**                                                                                |
| **Business Applications**        | Demand Forecasting, Inventory Planning, Workforce Scheduling, Operational Decision-Making |

---

# 📈 Key Findings

* Multiple forecasting models were successfully developed and evaluated.
* SARIMA achieved the strongest overall forecasting performance across all evaluated models.
* Prophet effectively captured long-term trend and seasonal patterns.
* Advanced Prophet demonstrated the benefits of incorporating external regressors.
* LSTM successfully modelled nonlinear temporal relationships but required greater computational resources.
* Comparative evaluation identified SARIMA as the most accurate and reliable forecasting model for this dataset.

---

# 🏢 Business Applications

This forecasting solution can support a wide range of retail business applications including:

* Demand Forecasting
* Inventory Optimisation
* Supply Chain Planning
* Workforce Scheduling
* Financial Forecasting
* Sales Planning
* Strategic Decision-Making

---

# 📁 Repository Structure

```text
Retail-Sales-Forecasting/
│
├── README.md
├── requirements.txt
├── .gitignore
├── data.zip
├── Retail_Sales_Forecasting.ipynb
└── images/
```

---

# 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/<your-github-username>/Retail-Sales-Forecasting.git
```

Navigate into the project directory:

```bash
cd Retail-Sales-Forecasting
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Extract **data.zip** into the project directory (if required).

Launch Jupyter Notebook or Visual Studio Code and open:

```text
Retail_Sales_Forecasting.ipynb
```

Run the notebook sequentially from top to bottom to reproduce the complete analysis and forecasting results.

---

# 📷 Visualisations

The notebook contains interactive visualisations covering exploratory data analysis, time series decomposition, forecasting models, and model comparison.

Key static visualisations will be added to this repository in a future update.

---

# 🔮 Future Improvements

Potential future enhancements include:

* Hyperparameter optimisation for all forecasting models
* Automated forecasting pipeline
* Interactive forecasting dashboard using Streamlit
* Cloud deployment
* Real-time forecasting using streaming data
* Automated model monitoring and retraining

---

# 👨‍💻 Author

**Faisal Chohan**
Data Scientist | Machine Learning | NLP | Time Series Forecasting | AWS (SageMaker, Athena, QuickSight) | IoT & Energy Analytics
📍 Melbourne, Australia
GitHub: https://github.com/faisalnchohan786
LinkedIn: https://www.linkedin.com/in/faisal-nadeem-chohan-ab136561/

---

# 🙏 Acknowledgements

* Kaggle for providing the Corporación Favorita Grocery Sales Forecasting dataset.
* The open-source Python community for the forecasting, machine learning, and visualisation libraries used throughout this project.

---

# 📄 License

This project is intended for educational, research, and professional portfolio purposes.
