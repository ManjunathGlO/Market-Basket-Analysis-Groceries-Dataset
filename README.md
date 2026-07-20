


<img width="1536" height="1024" alt="ChatGPT Image Jul 5, 2026, 03_35_05 PM" src="https://github.com/user-attachments/assets/f450911b-e5e1-4379-87db-dafa7ede057d" />

<h3 align="center">
  <a href="./MarketBasketAnalysis.ipynb">
    <strong>📓 View Jupyter Notebook »</strong>
  </a>
</h3>


# 🛒 Market Basket Analysis using Apriori Algorithm

A Data Mining project that applies the **Apriori Algorithm** to supermarket transaction data to discover frequent itemsets and generate association rules. The project identifies products that are frequently purchased together, enabling retailers to optimize product placement, cross-selling, promotional campaigns, and inventory management.

---

## 📌 Business Problem

Retailers collect thousands of customer transactions every day but often struggle to identify hidden purchasing patterns.

The objective of this project is to analyze customer buying behavior and answer business questions such as:

- Which products are most frequently purchased?
- Which products are commonly bought together?
- What product combinations should be promoted?
- How can retailers increase cross-selling opportunities?
- Which association rules provide the strongest business value?

---

## 🎯 Objectives

- Analyze supermarket transaction data.
- Discover frequent itemsets using the Apriori algorithm.
- Generate association rules.
- Evaluate rules using Support, Confidence, and Lift.
- Extract actionable business insights for retail decision-making.

---

## 🔄 Methodology

### 1. Data Collection
- Loaded the Groceries transaction dataset.

### 2. Data Preprocessing
- Converted transaction records into one-hot encoded format using **TransactionEncoder**.
- Prepared data for association rule mining.

### 3. Frequent Itemset Mining
- Applied the Apriori algorithm with a minimum support threshold of **2%**.

### 4. Association Rule Mining
- Generated association rules.
- Evaluated rules using:
  - Support
  - Confidence
  - Lift

### 5. Business Insights
- Identified top-selling products.
- Discovered products frequently purchased together.
- Recommended opportunities for product bundling and store layout optimization.

---

## 📊 Key Features

- Transaction Data Analysis
- Frequent Itemset Mining
- Apriori Algorithm
- Association Rule Mining
- Support Analysis
- Confidence Analysis
- Lift Analysis
- Retail Business Insights

---

## 📈 Key Insights

- Analyzed **9,835 supermarket transactions** containing **169 unique products**.
- Identified the top-selling products based on support.
- Generated frequent itemsets with minimum support of **2%**.
- Built association rules to uncover customer purchasing behavior.
- Discovered strong relationships between products such as **Whole Milk**, **Yogurt**, and **Other Vegetables**, helping identify effective cross-selling opportunities. :contentReference[oaicite:1]{index=1}

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- MLxtend
- Apriori Algorithm
- Jupyter Notebook

---

## 📂 Project Structure

```
Market-Basket-Analysis/
│
├── data/
│   └── groceries.csv
│
├── notebooks/
│   └── MarketBasketAnalysis.ipynb
│
├── images/
│   ├── support_chart.png
│   ├── association_rules.png
│   ├── frequent_itemsets.png
│   └── lift_analysis.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 💼 Skills Demonstrated

- Data Mining
- Market Basket Analysis
- Association Rule Learning
- Apriori Algorithm
- Business Analytics
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Retail Analytics
- Python Programming
- Data Visualization

---

## 🚀 Future Improvements

- FP-Growth Algorithm for faster pattern mining.
- Interactive dashboards using Power BI or Tableau.
- Real-time recommendation system for retailers.
- Customer segmentation integrated with association rules.
- Automated product bundling recommendations.

---

## 📌 Conclusion

This project demonstrates how association rule mining can uncover hidden purchasing patterns from retail transaction data. By applying the Apriori algorithm, retailers can optimize product placement, improve cross-selling strategies, design targeted promotions, and make data-driven decisions that enhance customer experience and increase sales.

## 👤 Author

**Manjunath G L**  
> - 💼 Aspiring Data Analyst
> - 📍 Bengaluru, India 
> - 📧 Email: manjunathgl064@gmail.com 

If you want to contact me, you can reach me through below handles.

<a href="https://www.linkedin.com/in/manjunathgl/" target="_blank">
  <img src="https://img.shields.io/badge/ManjunathGL-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="linkedin"/>
</a>

<a href="https://github.com/ManjunathGlO" target="_blank">
  <img src="https://img.shields.io/badge/ManjunathGl-20232A?style=for-the-badge&logo=Github&logoColor=white" alt="Twitter"/>
</a>


  ## 📄 License

- This project is licensed under the MIT License — you are free to use, modify, and distribute the code with proper attribution.
- Feel free to adapt it for academic, personal, or commercial use.


## Show your support
Give a ⭐️ if you like this project!
