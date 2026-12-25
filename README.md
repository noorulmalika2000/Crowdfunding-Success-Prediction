# Crowdfunding Campaign Success Prediction
Classification Algorithms Model Building
## Models
Random Forest, KNN, Decision Tree, Naive Bayes, SVM
## Results (test data)
| Model | Accuracy | F1-Score |
|---|---|---|
| SVM | 99.93% | 99.93% |
| Decision Tree | 99.20% | 99.20% |
| Random Forest | 93.71% | 93.46% |
| Naive Bayes | 66.83% | 61.12% |
| KNN | 59.81% | 59.06% |
## Best Model
SVM
## Note
IsSuccessful matches RaisedAmount >= GoalAmount in all rows (data leakage), so the model cannot reliably predict success before a campaign launches.

## Trained Models
All trained models (file too large for GitHub):
[Download all_models.pkl](https://drive.google.com/file/d/1cE7yhokHE7oMC7P731z0fKlar-oOu-A4/view?usp=sharing)
