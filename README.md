# Cognifyz Data Science Internship – Level 1 & Level 3

**Intern:** K Abhiram Reddy  
**Email:** k.abhiram9999@gmail.com  
**GitHub:** [abhirambuilds](https://github.com/abhirambuilds)  
**LinkedIn:** [kabhiramreddy28](https://www.linkedin.com/in/kabhiramreddy28/)  

---

## 📌 About this Project
This repository contains my Data Science internship project completed at **Cognifyz Technologies (Sep 2025)**.  

I selected **Level 1 and Level 3 tasks**. The goal was to:  
1. Perform Exploratory Data Analysis (EDA).  
2. Understand key patterns in cuisines, costs, and ratings.  
3. Build a predictive model for restaurant ratings.  

The dataset contains restaurant information such as cuisines, city, cost, and ratings.  

---

## 📂 Repository Structure
- **data/** → Dataset (`Dataset.csv`, ~2MB)  
- **notebooks/** → Jupyter/Colab notebooks with EDA + modeling  
- **models/** → Saved RandomForest model (`rf_pipeline.joblib`)  
- **outputs/** → Predictions and CSV outputs  
- **figures/** → Plots and visualizations (`actual_vs_pred.png`, `feature_importance.png`)  
- **docs/** → Proofs (submission receipt, LinkedIn post, notes)  
- **README.md** → Project overview  

---

## 📊 Results
**Model Performance (RandomForest Regressor):**
- RMSE ≈ **0.32**  
- MAE ≈ **0.21**  
- R² ≈ **0.95**

**Key Insights:**
- Votes had the strongest correlation with ratings.  
- **North Indian cuisine** was most common (3,900+ restaurants).  
- **Sandwich cuisine** had the highest average rating (for cuisines with ≥30 restaurants).  
- Online delivery & table booking features had **minimal impact** on ratings.  
- Some cities (e.g., **Abu Dhabi, Agra**) appeared as influential in the model.  

---

## ⚙️ How to Run
```bash
# 1. Clone this repository
git clone https://github.com/abhirambuilds/Cognifyz_DS_Project.git

# 2. Enter the project folder
cd Cognifyz_DS_Project

# 3. (Optional) Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate      # On Windows
source venv/bin/activate   # On Linux/Mac

# 4. Install dependencies
pip install pandas numpy scikit-learn seaborn folium joblib

# 5. Open the notebook
jupyter notebook notebooks/Cognifyz_DS_Level1_3.ipynb
# OR open it directly in Google Colab

# 6. Ensure dataset is available
# data/Dataset.csv (~2MB)

# 7. Run all cells to generate outputs, predictions, and figures

📝 Notes

All analysis and code were completed during my Cognifyz internship.

Dataset is included (data/Dataset.csv, ~2MB) for reproducibility.

---
