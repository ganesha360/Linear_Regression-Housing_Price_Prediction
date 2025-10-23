# 🧮 Linear Regression – Housing Price Prediction

## 📘 Project Overview  
This project focuses on implementing **Simple and Multiple Linear Regression** using the **Housing dataset**.  
The goal is to understand how different features (like area, bedrooms, bathrooms, etc.) affect the **house price**, and evaluate model performance using standard regression metrics.

---

## 🧰 Tools & Libraries Used  
- **Python**  
- **Pandas** – for data handling  
- **NumPy** – for numerical operations  
- **Matplotlib / Seaborn** – for visualizations  
- **Scikit-learn** – for model training, encoding, and evaluation  

---

## 🧩 Steps Performed  

### 1️⃣ Import & Explore Data  
- Loaded the dataset using Pandas.  
- Checked for null values and data types.  
- Explored dataset summary using `.info()` and `.describe()`.

### 2️⃣ Data Preprocessing  
- Encoded categorical columns (like `mainroad`, `furnishingstatus`, etc.) using **LabelEncoder**.  
- Verified data is numeric and ready for regression.

### 3️⃣ Split Dataset  
- Split the data into **80% training** and **20% testing** using `train_test_split()`.

### 4️⃣ Train the Linear Regression Model  
- Used `LinearRegression()` from Scikit-learn.  
- Fitted the model on training data.  
- Extracted **coefficients** and **intercept** to understand feature importance.

### 5️⃣ Evaluate Model  
- Calculated:
  - **MAE** – Mean Absolute Error  
  - **MSE** – Mean Squared Error  
  - **R²** – Coefficient of Determination  
- Checked model accuracy and performance on unseen data.

### 6️⃣ Visualization  
| Visualization | Purpose |
|----------------|----------|
| `sns.scatterplot()` | Compare actual vs predicted prices |
| `sns.regplot()` | Show regression line for single features |
| `plt.plot()` | Visualize residuals and trends |

---

## ✅ Results  
- Model trained successfully on the Housing dataset.  
- Obtained performance metrics (**MAE**, **MSE**, **R²**) to assess prediction quality.  
- Found strong linear relationships between **area** and **price**.  
- Visualizations clearly showed positive trends between key features and target variable.

---

## 💾 Files Included  
- `Housing.csv` — Original dataset  
- `Linear_Regression_Housing.ipynb` — Full implementation code  
- `README.md` — Project documentation  

---

## 📚 Learning Outcome  
From this project, I learned how to:
- Build and evaluate a **Linear Regression** model using Scikit-learn.  
- Interpret **coefficients** and **intercept** in regression.  
- Understand and visualize **relationships** between features and target.  
- Measure model accuracy using **MAE, MSE, and R²**.

---

## 🧑‍💻 Author  
**Ganesh R**  
*(Junior AI/ML Engineer – Trainee)*   
