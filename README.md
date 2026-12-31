![Animated illustration of Fraud detection](docs/project-motion.svg)

# Credit card fraud detection

A random forest ranks transactions by their estimated probability of fraud. Start with class counts, compare transaction amounts and inspect the confusion matrix on a stratified holdout.

**[Open the notebook on GitHub](Untitled.ipynb)**

## Reproduce the experiment

Supply **creditcard.csv** locally. It is absent from this repository. Use authorized anonymized numeric data with Amount and Class, where 0 means legitimate and 1 means fraud. Keep raw financial records private.

From the repository root, run these commands in a fresh Python 3.12 environment.

```sh
python -m pip install jupyterlab numpy matplotlib seaborn scikit-learn pandas
python -m jupyter lab "Untitled.ipynb"
```

Select the environment’s kernel and run the cells in order. The working directory should be the notebook’s folder.

## Reading the result

Look at recall for class 1 to see how many flagged cases the model recovers. Precision measures how many alerts are correct. The notebook also reports average precision across thresholds. A random split cannot establish performance on future transactions.

---

<p align="center">
  <a href="https://github.com/rishav-84ya"><img src="https://raw.githubusercontent.com/rishav-84ya/rishav-84ya/main/art/rishav.png" width="54" height="54" alt="Rishav Chaurasiya pixel portrait"></a><br>
  <strong>Rishav Chaurasiya</strong><br>
  <a href="https://github.com/rishav-84ya">GitHub profile · @rishav-84ya</a> &nbsp; · &nbsp; <a href="https://github.com/rishav-84ya/Credit-Card-Fraud-Detection_ML">Repository</a> &nbsp; · &nbsp; <a href="https://github.com/rishav-84ya?tab=repositories">All projects</a>
</p>
