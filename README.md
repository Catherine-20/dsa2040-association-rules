# DSA2040: Association Rule Mining

## Author
Ingabire Catherine-671041

## Dataset
- **Name:** Groceries Dataset  
- **Description:** Transactions of grocery items purchased by customers. Each row represents a single item bought on a specific date.  
- **Source:** [Kaggle Groceries Dataset](https://www.kaggle.com/datasets/heeraldedhia/groceries-dataset)

## Objective
Explore association rule mining to discover relationships between items purchased together using Python.

## Project Structure
dsa2040-association-rules/
├── data/ # Dataset
│ └── Groceries_dataset.csv
├── notebooks/ # Jupyter Notebook
│ └── association_rules.ipynb
├── visuals/ # Plot images
│ └── top10_frequent_itemsets.png
├── report/ # Short report summarizing findings
│ └── report.md
├── requirements.txt # Python dependencies
└── README.md # This file

## Key Steps
1. **Data Loading and Cleaning**  
   - Removed duplicates and missing values.  
   - Converted transactional data into basket format.

2. **Frequent Itemset Mining**  
   - Used the Apriori algorithm with minimum support thresholds 0.01 and 0.03.  
   - Identified top frequent itemsets and visualized the top 10.

3. **Association Rule Generation**  
   - Generated rules using support, confidence, and lift.  
   - Selected and interpreted 3 interesting rules.

4. **Visualization**  
   - Top 10 frequent itemsets plotted in `visuals/top10_frequent_itemsets.png`.

## Libraries Used
- pandas  
- numpy  
- mlxtend  
- matplotlib  
- seaborn (optional)

## Sample Outputs
### Top 10 Frequent Itemsets
![Top 10 Frequent Itemsets](visuals/top10_frequent_itemsets.png)

### Example Association Rules
| Antecedent       | Consequent       | Support | Confidence | Lift |
|-----------------|-----------------|--------|------------|------|
| {whole milk}     | {yogurt}        | 0.18   | 0.42       | 1.6  |
| {rolls/buns}     | {sausage}       | 0.12   | 0.35       | 1.5  |
| {root vegetables}| {tropical fruit}| 0.08   | 0.31       | 1.3  |

## Usage
1. Install dependencies:

```bash
pip install -r requirements.txt
Insights

Association rules help cross-selling and product placement in stores.

Stores can use these patterns to optimize inventory and promotions.

Rules with high lift and confidence indicate strong item relationships.
