# Data Mining — Association Rules & Classification

Python notebooks exploring frequent-pattern mining, market-basket analysis and supervised classification.

## Experiments

| Experiment | Algorithms | Files |
| --- | --- | --- |
| Association rule mining | Apriori | [Notebook](Assignment01%2C02/Apriori%20%281%29.ipynb) |
| Frequent pattern mining | FP-Growth | [Notebook](Assignment01%2C02/FP%20growth.ipynb) |
| Algorithm comparison | Apriori and FP-Growth | [Notebook](Assignment01%2C02/both.ipynb) · [Report](Assignment01%2C02/Comparison_Report.pdf) |
| Bank marketing classification | Decision tree, extracted rules, Gaussian Naive Bayes | [Notebook](Assignment03/assignment3_code%20%281%29.ipynb) · [Report](Assignment03/DM_Assignment_03.pdf) |

## Market-basket analysis

Transaction preparation, frequent itemsets, support, confidence, lift, KULC and imbalance ratio are explored across the association-rule experiments. The [groceries dataset](Groceries_dataset.csv) is included.

## Classification

The bank marketing experiment predicts term-deposit subscription and compares classification algorithms using accuracy, precision, recall, F1-score and confusion matrices. It also includes decision-tree visualization and IF–THEN rule extraction.

## Run the notebooks

```bash
pip install numpy pandas matplotlib seaborn scikit-learn mlxtend apyori jupyter
jupyter notebook
```

Check individual notebook imports and dataset paths. The bank marketing notebook expects /kaggle/input/bank-marketing/bank-additional-full.csv with semicolon delimiters; this file is not included. Obtain the dataset before rerunning.

## Author

[Namra Noor](https://github.com/NamraNoor)
