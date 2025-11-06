# DSA2040: Association Rule Mining Report

## Author
Ingabire Catherine-671041

## 1. Data Preparation
- **Dataset:** Groceries dataset (Kaggle)  
- **Description:** Each row represents a single item purchased by a customer on a particular date.  
- **Cleaning:** Removed duplicate rows and missing values.  
- **Transformation:** Grouped items by `Member_number` and `Date` to create a basket format suitable for association rule mining.

## 2. Frequent Itemset Mining
- **Algorithm used:** Apriori  
- **Minimum support thresholds tested:** 0.01 and 0.03  
- **Findings:**  
  - Top frequent itemsets with min_support=0.01:
    - {whole milk}  
    - {other vegetables}  
    - {rolls/buns}  
    - {soda}  
    - {yogurt}  
  - Higher support thresholds produced fewer frequent itemsets, capturing only the most common purchases.

- **Visualization:** See `visuals/top10_frequent_itemsets.png` showing top 10 frequent itemsets.

## 3. Association Rule Generation
- **Metrics used:** Support, Confidence, Lift  
- **Rules identified:** Example of 3 interesting rules:
  1. **{whole milk} → {yogurt}**  
     - Confidence: 0.42, Lift: 1.6  
     - Interpretation: Customers who buy whole milk often buy yogurt as well.
  2. **{rolls/buns} → {sausage}**  
     - Confidence: 0.35, Lift: 1.5  
     - Interpretation: Bread buyers are likely to also buy sausage.
  3. **{root vegetables} → {tropical fruit}**  
     - Confidence: 0.31, Lift: 1.3  
     - Interpretation: People who buy root vegetables tend to also buy tropical fruits.

## 4. Insights
- Grocery stores can use these rules for **cross-selling** or **promotion planning**.  
- Understanding item associations helps optimize **product placement** and **inventory management**.

## 5. Libraries Used
- pandas, numpy  
- mlxtend  
- matplotlib
