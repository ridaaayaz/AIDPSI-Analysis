# AI Developer Productivity and Stress Index (AIDPSI) Analysis

**Course:** Data Science  
**Author:** Rida Ayaz (023-23-0072)  

## Project Overview
This project analyzes the **AI Developer Productivity and Stress Index (AIDPSI)** dataset to study the impact of AI-assisted tools on software developer productivity and stress. The study uses machine learning techniques to identify key factors influencing developer performance, cognitive load, and mental well-being.

The analysis helps organizations balance AI adoption and developer mental workload, providing actionable insights to optimize workflows and reduce cognitive stress.

---

## Dataset
- **Source:** AIDPSI dataset containing structured behavioral, coding-related, and cognitive metrics.  
- **Size:** 1,000 developers  
- **Features include:**  
  - Coding hours, lines of code, bugs fixed/found  
  - AI tool usage hours  
  - Sleep duration, cognitive load, coffee intake  
  - Errors, commits  
- **Targets:** Task success rate (productivity) and stress level  

---

## Methodology
The project follows a standard data science workflow:

1. **Data Collection and Loading** – Retrieve and load the dataset.  
2. **Data Cleaning** – Handle missing values, inconsistencies, and irrelevant records.  
3. **Exploratory Data Analysis (EDA)** – Visualizations and statistical summaries to explore feature relationships.  
4. **Feature Selection** – Identify key variables influencing productivity and stress.  
5. **Model Training** – Machine learning models applied:
   - **Linear Regression** – Predict stress levels  
   - **Decision Tree Classifier** – Classify productivity levels  
6. **Evaluation** – Metrics used:
   - Productivity: Accuracy, Precision, Recall, F1-score  
   - Stress: MAE, RMSE, R² Score  
7. **Insights & Recommendations** – Analyze results to provide actionable guidance.

---

## Tools and Technologies
- **Python** – primary language for analysis  
- **Pandas & NumPy** – data manipulation and numerical computations  
- **Matplotlib & Seaborn** – visualizations  
- **Scikit-learn** – machine learning and model evaluation  

---

## Key Findings
- **Cognitive Load** is the most significant factor influencing productivity and stress.  
- Moderate AI tool usage improves productivity, but excessive use increases stress.  
- Sleep duration and balanced workload are critical for maintaining performance.  
- Productivity classification and stress prediction models achieved reliable performance with Decision Tree and Linear Regression.  

---

## Practical Recommendations
- Use AI tools as supportive aids, not continuous decision-makers.  
- Monitor AI usage to avoid cognitive overload.  
- Encourage healthy work habits (sleep, reasonable task durations).  
- Minimize unnecessary interruptions from AI tools to reduce mental fatigue.  
- Incorporate mental well-being metrics alongside productivity measures.  

---

## Experimental Setup
- **Data Split:** 80% training, 20% testing  
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score for productivity; MAE, RMSE, R² for stress  
- **Visualization:** Heatmaps, scatter plots, box plots, bar charts  

---

## Workflow 
Data Collection → Data Cleaning → EDA → Feature Selection → Model Training → Evaluation → Insights & Recommendations