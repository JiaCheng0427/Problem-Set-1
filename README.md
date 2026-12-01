Classification: Ranking Is Not Calibration

Objective

I wanted to see if a model with a good AUC also gives accurate default probabilities.

Methodology

Simulated 8,000 loans and fitted a logistic regression and a random forest.

Compared AUC, Brier scores, and reliability diagrams.

Trained another random forest using a balanced sample.

Applied Platt scaling and isotonic regression.

Compared decision costs before and after calibration.

Calculated the expected calibration error and completed src/classify_tools.py.

Key Findings

The logistic model had an AUC of 0.8389, and the random forest had an AUC of 0.8232. The highest predicted probability from the forest was 0.735.

The balanced forest had an AUC of 0.8249, but its average predicted default rate was 38.8%, compared to the actual rate of 13.3%.

After Platt scaling, the Brier score decreased from 0.1710 to 0.0930, while the AUC stayed the same. The cost per 1,000 decisions decreased from 791.7 to 508.3. The calibration error also dropped from 0.2613 to 0.0242.

I learned that a model can rank borrowers well but still give inaccurate probabilities.
