# Predicting the Hazardous Nature of Near-Earth Objects (Asteroids)

## 📌 Project Overview
NASA classifies an asteroid as a **Potentially Hazardous Asteroid (PHA)** primarily based on two key characteristics: **Minimum Orbit Intersection Distance (MOID)** and **Absolute Magnitude (H)**. This project, however, explores whether **other orbital and physical parameters** can effectively predict if an asteroid is hazardous, especially in scenarios where MOID and H are unavailable.

The analysis follows a comprehensive machine learning workflow, which includes:
- **Data Loading and Preprocessing**: Initial preparation and cleaning of the dataset.
- **Feature Selection**: Identifying and selecting the most relevant attributes for the prediction task.
- **Exploratory Data Analysis (EDA)**: Visualizing data to gain insights into its distribution and relationships.
- **Model Training and Evaluation**: Applying and testing multiple machine learning algorithms.
- **Comparison of Performance**: Benchmarking the results of different classifiers.

---

## 📂 Dataset
- **Source:** NASA Asteroids Dataset (Kaggle)
- **Size:** Approximately 4687 asteroids
- **Features:** 40 attributes including diameter, velocity, miss distance, etc.

The dataset was first loaded into a pandas DataFrame, revealing a size of (4687, 40). A crucial initial check confirmed that there were **no missing values**, which is an excellent starting point for modeling.

---

## ⚙️ Steps Followed

### 1. Importing Libraries
The project uses a standard set of libraries for data science and machine learning in Python:
- `pandas`, `numpy`: For efficient data manipulation and numerical operations.
- `matplotlib`, `seaborn`, `plotly`: For creating informative and interactive data visualizations.
- `scikit-learn`, `xgboost`: For implementing various machine learning models and evaluating their performance.

### 2. Data Preprocessing and Feature Engineering
This step involved refining the dataset for better model performance and interpretability.
- **Dropping Irrelevant Columns**: Several columns that are unique identifiers or provide no predictive value, such as 'Neo Reference ID', 'Name', and 'Equinox', were removed.
- **Handling Correlated Variables**: A key part of the preprocessing was addressing multicollinearity. Highly correlated features were identified and reduced to a single representative variable to avoid redundancy. For instance, only a single feature for diameter (e.g., `Est Dia in KM(min)`), speed (`Relative Velocity km per hr`), and distance (`Miss Dist.(kilometers)`) was kept, simplifying the model while retaining essential information.

### 3. Exploratory Data Analysis (EDA)
EDA was performed to understand the dataset's characteristics and relationships between features.
- **Correlation Analysis**: A **heatmap** was generated to visualize the correlation matrix of the features. This helped in identifying both highly correlated features that needed to be reduced and features that had a strong correlation with the target variable, 'Hazardous'.
- **Class Distribution**: The distribution of hazardous versus non-hazardous asteroids was examined to understand the class balance, which is important for selecting appropriate evaluation metrics.
- **Feature Visualizations**: The distributions of key numerical features were plotted to identify any outliers or unusual patterns.

### 4. Model Training and Evaluation
The core of the project involved training and evaluating several machine learning classifiers to find the most suitable model. The models were chosen to represent a range of complexity and approach:
- **Naïve Bayes**: A simple, fast, and effective probabilistic classifier.
- **Logistic Regression**: A robust linear model that provides interpretable results.
- **Support Vector Machine (LinearSVC)**: A powerful model for finding the optimal decision boundary.
- **Random Forest Classifier**: An **ensemble** method that combines multiple decision trees to improve accuracy and reduce overfitting.
- **Gradient Boosting**: Another powerful ensemble method that builds models sequentially, with each new model correcting the errors of the previous ones.
- **XGBoost**: An optimized implementation of gradient boosting known for its speed and performance.

The performance of each trained model was rigorously evaluated using a set of standard metrics:
- **`classification_report`**: Provides a summary of **precision**, **recall**, and **F1-score**, giving a detailed view of a model's performance on each class.
- **Confusion Matrix**: A table that visualizes the performance of the model, showing the number of **true positives**, **true negatives**, **false positives**, and **false negatives**.
- **ROC Curve & AUC Score**: The Receiver Operating Characteristic curve and the Area Under the Curve score were used to evaluate the models' ability to discriminate between the positive and negative classes.

---

## ✅ Results
The project successfully demonstrated that orbital and physical parameters other than MOID and H can provide significant predictive power in identifying potentially hazardous asteroids. The analysis and subsequent model training yielded the following key findings:
- **Feature Engineering**: The process of removing redundant and irrelevant features improved the interpretability of the models without sacrificing performance.
- **Model Performance**: **Ensemble methods**, particularly **Random Forest**, **Gradient Boosting**, and **XGBoost**, consistently achieved higher performance metrics compared to the simpler, non-ensemble models, highlighting their effectiveness on this dataset.

---

## 🚀 How to Run
To replicate this project, follow these steps:
1.  **Clone the repository** or **download the Jupyter Notebook file**.
2.  **Install dependencies** by running the following command in your terminal:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Run the Jupyter Notebook** using the following command:
    ```bash
    jupyter notebook Predict_Hazardous_Nature_of_Asteroids.ipynb
    ```

---

## 📌 Dependencies
- Python 3.x
- numpy
- pandas
- seaborn
- matplotlib
- plotly
- scikit-learn
- xgboost

---

## 📊 Conclusion
This project provides a compelling demonstration of how machine learning can be applied to astronomical data to solve complex classification problems. It highlights the value of careful data preprocessing and the superior performance of ensemble learning models in this context. The results show that reliable predictions of asteroid hazard can be made even with a limited set of non-standard features.
