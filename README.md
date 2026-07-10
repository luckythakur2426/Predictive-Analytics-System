# Predictive Analytics System: Multi-Class Demand Forecasting & Business Intelligence

---

## 📌 Project Overview

This project focuses on transitioning from descriptive, historical analytics to advanced forward-looking predictive modeling. Utilizing a sales transaction retail dataset, this study implements an end-to-end Machine Learning pipeline to categorize and forecast consumer product demand categories (QuantityCategory). By isolating pricing variations, temporal purchase behaviors, and geographic trends, this system bridges data engineering with predictive business intelligence to optimize inventory control and streamline supply chain logistics.

---

## 🛠️ Tech Stack & Workflow

* **Data Preprocessing & Engineering:** Python (Pandas, NumPy) for handling missing parameters, null values, structural duplicates, and outlier elimination.
* **Data Validation Architecture:** 80/20 Chronological Time-Based Data Split to preserve natural temporal progression and prevent historical data leakage during evaluation.
* **Machine Learning Engine:** Scikit-Learn pipeline training a supervised Multi-Class **Random Forest Classifier** algorithm.
* **Insights & Performance Evaluation:** Matplotlib & Seaborn for generating model accuracy metrics, confusion matrices, and feature importance rankings.
* **Business Intelligence & Architecture:** Power BI Data Modeling to visualize multi-class predictions, asset schemas, and live diagnostic reporting dashboards.

---

## 📊 Key Analysis Points & Insights

* **Temporal Demand Densities:** Model feature tracking indicates high sensitivity toward seasonal, weekly, and hourly transactional trends, mapping exact cyclical consumer behaviors.
* **Elasticity & Pricing Inferences:** Feature importance matrix rankings consistently reveal that minor pricing adjustments dynamically dictate rapid transitions across demand category bounds.
* **Regional Demand Variations:** Multi-class outputs emphasize distinct geographic purchasing clusters, highlighting unique local market demand variations across store distribution points.

---

## 📈 Visualizations & Dashboards

The underlying data infrastructure and dashboard assets systematically map out historical vs. predicted analytics across a highly structured 8-chart suite:
* **Exploratory & Structural Trends:** Visual distributions of target classes alongside multi-feature correlation matrices.
* **Model Performance Diagnostics:** Multiclass confusion matrices, operational ROC curves, and strict training vs. validation accuracy plots.
* **Business Drivers:** Definitive Feature Importance charts pointing out the exact variables fueling model prediction logic.

---

## 💡 Core ML Features & Target Predictors

The predictive model evaluates operational data variables to calculate the precise probabilities of the multi-class target variable:
* **Target Output Variable:** `QuantityCategory` (Multi-class demand scaling).
* **Primary Pricing Features:** Unit prices, discount applications, and calculated transaction totals.
* **Primary Temporal Features:** Timestamps broken down into purchase hours, day-of-week trends, and month-over-month cycles.
* **Primary Spatial Features:** Regional customer hubs, geographical distribution nodes, and retail point location data.

---

## 🎯 Strategic Recommendations

* **Proactive Stock Optimization:** Feed the system's demand forecasting data directly into retail enterprise resource planning (ERP) systems to mitigate overstocking issues and prevent unexpected out-of-stock events.
* **Dynamic Regional Pricing:** Use the feature importance and location insights to shift from static pricing models to highly profitable localized and time-of-day pricing strategies.
* **Automated Forecasting Infrastructure:** Convert the static machine learning script pipeline into a live, automated pipeline that periodically updates the Power BI data model with new transaction data.
