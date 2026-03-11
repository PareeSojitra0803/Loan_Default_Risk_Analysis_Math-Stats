# 📊 Loan Default Risk Analysis
### Statistical & Linear Algebra Analysis of Loan Applications

This project analyzes a **loan application dataset** using core concepts from **statistics, probability, and linear algebra** to evaluate potential loan default risk.

The goal is to demonstrate how mathematical and statistical techniques can help **financial institutions assess credit risk and understand customer financial behavior**.

---

# 📁 Project Structure

```
Loan Default Risk Analysis/
│
├── Loan_Applications_Dataset.csv
├── Loan_Default_Risk_Analysis.ipynb
├── Theory_Report.pdf
├── README.md
│
└── Screenshots/
├── mean_median_mode.png
├── histogram_credit_score.png
├── qq_plot_income.png
└── contingency_table.png
```


---

# 📂 Project Files

| File | Description |
|-----|-------------|
| 📄 **Dataset** | [Loan_Applications_Dataset.csv](Loan_Applications_Dataset.csv) |
| 📓 **Jupyter Notebook** | [Loan_Default_Risk_Analysis.ipynb](Loan_Default_Risk_Analysis.ipynb) |
| 📑 **Theory & Practical Report** | [Theory_Report.pdf](Theory_Report.pdf) |
| 📷 **Output Screenshots** | [Screenshots Folder](Screenshots/) |

---

# 📊 Dataset Description

The dataset contains **5000 loan application records** with the following attributes:

| Feature | Description |
|------|-------------|
| Customer_ID | Unique identifier of the customer |
| Age | Age of the applicant |
| Income | Annual income of the customer |
| Loan_Amount | Requested loan amount |
| Credit_Score | Creditworthiness score |
| Loan_Term | Loan repayment duration (months) |
| Default_Status | Indicates whether the customer defaulted (Yes/No) |

---

# 📘 Exam Task Overview

The project was completed as part of a **Mathematics & Statistics Practical Examination** involving both **theory and Python-based data analysis**.

### Part A — Theory
Concepts explained:

- Mean, Median, Mode  
- Variance & Standard Deviation  
- Random Variables  
- Conditional Probability  
- Bayes Theorem  
- Empirical vs Theoretical Probability  
- Poisson Distribution  
- Eigenvalues & Eigenvectors in data analysis  

---

### Part B — Practical Analysis

The dataset was analyzed using **Python (Pandas, NumPy, Matplotlib, Seaborn, SciPy)**.

Main analysis sections:

1️⃣ **Central Tendency & Dispersion**

- Mean
- Median
- Mode
- Variance
- Standard Deviation
- Range

---

2️⃣ **Probability & Events**

- Probability of loan default
- Contingency table between **Credit Score Category** and **Default Status**
- Conditional probability of default

---

3️⃣ **Distributions & Visualization**

- Credit Score Histogram with Gaussian curve
- Skewness and Kurtosis analysis
- Q-Q Plot for income distribution

---

4️⃣ **Linear Algebra Application**

Financial variables were treated as vectors:
* Vector = [Income, Loan_Amount]


Operations performed:

- Dot Product
- Vector Norm
- Angle Between Vectors

These operations demonstrate how **linear algebra concepts are applied in data analysis and machine learning**.

---

# 📈 Sample Outputs

### Central Tendency & Dispersion

![Statistics Summary](Screenshots/mean_median_mode.png)

>The average customer income is around 60,000 while the average loan amount is about 19,800, indicating that loan sizes are generally moderate compared to customer income levels.

---

### Credit Score Distribution

![Credit Score Distribution](Screenshots/histogram_credit_score.png)

>The credit score histogram shows an approximately normal distribution centered around the mid-600s to 700 range, suggesting most applicants have average creditworthiness.

---

# 📊 Key Insights

| Insight | Explanation |
|------|-------------|
| 📉 Higher Default Risk | Customers with **credit scores below 600** have a significantly higher probability of loan default. |
| 📊 Credit Score Pattern | Credit scores follow an approximately **normal distribution centered around mid-range values**. |
| 💰 Income Distribution | Income shows **slight deviation from normal distribution** as observed in the Q-Q plot. |
| 💳 Loan Amount Variability | Loan amounts vary significantly between customers, indicating diverse borrowing needs. |
| 🏦 Financial Decision Support | Statistical analysis helps institutions **assess credit risk and improve lending decisions**. |

---

# 🛠 Technologies Used

| Tool | Purpose |
|----|--------|
| Python | Data analysis |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical plots |
| SciPy | Probability & statistical analysis |
| Jupyter Notebook | Implementation environment |

---

# 🎯 Conclusion

This project demonstrates how fundamental concepts from **statistics, probability, and linear algebra** can be applied to analyze financial datasets and evaluate loan default risk.

By combining theoretical knowledge with practical data analysis using Python, the study highlights the importance of **data-driven decision making in modern financial systems**.

---

# 👤 Author

***Paree Ghanshyambhai Sojitra***

>*Turning raw financial data into meaningful risk insights through statistics and mathematics.*



*Loan Default Risk Analysis*



---
---