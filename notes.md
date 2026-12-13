# Paper notes: Calibrating Probability with Undersampling

Paper: Dal Pozzolo et al., 2015

## 1. What problem are they solving?
=> They are solving the problem created by undersamping. Let's say in a dataset if there are 1% of fraud, then you undersample the dataset now it have 50% of fraud and 50% of normal transaction. Now if we run this model then the probability of fraud is high because it is taught like that. 

## 2. Why would a bank care?
=> Bank would care because if the model have high fraud probability then for the normal transaction also it will detect fraud on that and the transcation will be blocked.

## 3. What do they propose?
=> They propose a formula applied after training. It takes the inflated
probability from the undersampled model and uses beta (how much of the
normal class we threw away) to push it back down to p', which is closer
to the real-world probability. The model itself is not retrained.

## Key idea in my own words
After undersampling, the model's fraud probabilities are too high because the model are only taught with the fraud 
probability of almost 50%

## What I don't understand yet
=> How we can make high fraud probability to normal probability.


# DAY - 02
(227845, 30) (56962, 30)  # X_train.shape, X_test.shape
Class           # y_train.value_counts()
0    227451
1       394
Name: count, dtype: int64
Class          # y_test.value_counts()
0    56864
1       98
Name: count, dtype: int64
0.17292457591783889  # y-train fraud 
0.17204452090867595  # y-test fraud 


# DAY - 03

I think the model average predicted fraud probability will be higher than the real fraud rate of 0.17% because we have splited the data in two form, training and test. So I think this will affect the probability.

Result: mean prob 0.1806%, real rate 0.1720%, Brier 0.000377.
My reason was wrong: the split kept the same fraud rate. The model
is well calibrated because it trained on the real fraud rate.
Baseline to beat/compare against tomorrow.