# Diabetes: Which Health Measures Matter Most?

Compares logistic regression with a neural network for predicting diabetes, using the Pima Indians Diabetes dataset (768 women).

| Model | Accuracy | Recall |
|---|---|---|
| Logistic regression | 77% | 65% |
| Neural network | 68% | 33% |
| Always say "no diabetes" | 64% | 0% |

Glucose mattered most, followed by BMI and age. My first version named family history instead, because the columns were on different scales. The December 2026 update at the end of the notebook corrects this.

The best model still misses about a third of the people with diabetes, so it is not ready for real use.

## Files

- `Project2_Finished.ipynb`: the full project
- `diabetes.csv`: the data

[Project page](https://manuelbagasina.github.io/portfolio/projects/diabetes.html)
