# econ5200-lab17-diagnostic
# Classification: Ranking Is Not Calibration

## Objective
I wanted to compare logistic regression and random forest models and show why good ranking does not always mean accurate predicted probabilities.

## Methodology
- Simulated 8,000 loans using a known default model.
- Fitted logistic regression and a random forest with 200 trees and a maximum depth of 6.
- Compared the models using AUC, Brier scores, and reliability diagrams.
- Trained a second random forest on a balanced sample to see how changing the default rate affected predicted probabilities.
- Used Platt scaling on held-out rows to correct the balanced forest's probabilities.
- Compared lending decision costs, with a missed default costing 8 times as much as a false alarm.
- Wrote my own expected calibration error function and built a module to report discrimination and calibration separately.

## Key Findings
- Logistic regression had an AUC of 0.8389, compared to 0.8232 for the random forest. The forest's predictions never went above 0.735.
- The balanced forest had an AUC of 0.8249, but its mean predicted default rate was 38.8%, compared to the actual rate of 13.3%.
- Platt scaling improved the balanced forest's Brier score from 0.1710 to 0.0930 while keeping its AUC unchanged at 0.8178.
- Using the raw probabilities resulted in a cost of 791.7 per 1,000 decisions, compared to 508.3 after Platt scaling.
- My expected calibration error improved from 0.2613 to 0.0242 after Platt scaling.

This lab showed me that AUC alone does not tell the whole story. A model can rank loans well but still produce probabilities that are not accurate enough to use for real decisions.
