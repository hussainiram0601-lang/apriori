# Apriori Association Rule Learning

This project implements the **Apriori Algorithm** using the `apyori` library in Python to discover interesting relationships and associations between products hidden within transaction datasets. 

## 📌 Project Overview
The Apriori algorithm is a classic data mining technique used for **Market Basket Analysis**. It identifies frequent itemsets in a dataset and extends them to association rules. It answers questions like: *"If a customer buys item A, how likely are they to buy item B?"* 

This notebook processes transaction history, sets up key metrics (Support, Confidence, and Lift), and extracts actionable association rules to help with product placement, recommendation systems, or marketing strategies.

---

## 🗺️ Machine Learning Pipeline Structure

The repository follows a clean workflow visible in the notebook's table of contents:
1. **Environment Setup**: Installing the necessary `apyori` package directly via `pip`.
2. **Importing the Libraries**: Loading data manipulation and matrix utilities (`pandas`, `numpy`, `matplotlib`).
3. **Data Preprocessing**: Reformatting flat transaction files into list-of-lists matrices required by the Apriori model.
4. **Training the Apriori Model**: Initializing parameters for minimum support, confidence, lift, and minimum length requirements.
5. **Visualising & Displaying Results**: 
   * Extracting raw results from the Apriori generator object.
   * Structuring output into a clean, readable Pandas DataFrame.
   * Sorting association rules by descending Lift to uncover the strongest business insights.

---

## 🛠️ Prerequisites & Tech Stack

Ensure you have the required open-source libraries installed on your machine:

```bash
pip install numpy pandas matplotlib apyori
```

| Package / Library | Primary Responsibility |
| :--- | :--- |
| **Python 3.x** | Operational execution environment |
| **Apyori** | Rule generation algorithm core |
| **Pandas** | Tabular DataFrame structure and result sorting |
| **NumPy** | Data structure parsing and matrix utilities |
| **Matplotlib** | Output visualization utilities |

---

## 🚀 How to Run the Project

1. Clone this repository to your local system:
   ```bash
   git clone https://github.com
   ```
2. Place your transaction dataset (e.g., `Market_Basket_Optimisation.csv`) inside the project root folder.
3. Open `apriori.ipynb` inside **Google Colab**, **Jupyter Notebook**, or **VS Code**.
4. Run all cells sequentially (`Runtime > Run all` in Colab) to observe the generated rules.

---

## 🧠 Key Metrics Explained

The algorithm filters and extracts strong rules based on three critical parameters:
* **Support**: How frequently an itemset appears in the total dataset.
* **Confidence**: The directional reliability of the rule (how often item B is bought when item A is bought).
* **Lift**: The strength of the rule over random guessing (a Lift value $> 1$ indicates a strong dependent relationship).

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
# apriori
