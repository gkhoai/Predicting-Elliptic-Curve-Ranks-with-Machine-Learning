# Predicting Elliptic Curve Ranks with Machine Learning

A logistic regression model that classifies elliptic curves as rank 0 or rank 1
using their Frobenius traces at the first 200 primes, and tests how this signal
changes with the conductor.

## Motivation
Computing the rank of an elliptic curve directly is hard. Recent work on
"murmurations" shows that the average Frobenius traces of rank 0 and rank 1
curves oscillate in different patterns. This project tests whether a simple
classifier can learn that difference.

## Data
- 5,000 elliptic curves from the Cremona database (conductor < 10,000),
  downloaded from [JohnCremona/ecdata](https://github.com/JohnCremona/ecdata)
- Features: Frobenius traces a_p at the first 200 primes
- Labels: rank 0 and rank 1 (rank 2 curves are plotted but not used in the model)

## Methods
1. Plotted average Frobenius traces by rank to visualize murmuration patterns
2. Built two balanced subsets:
   - **Low conductor:** the 1,000 lowest-conductor curves of each rank (2,000 total)
   - **High conductor:** the 1,000 highest-conductor curves of each rank (2,000 total)
3. Trained logistic regression (scikit-learn) on each subset with an 80/20 train–test split
4. Compared test accuracy across subsets

## Results
| Training set | Test accuracy |
|---|---|
| Low-conductor curves | 97.25% |
| High-conductor curves | 94.75% |
| Both subsets combined | 96.00% |

- Frobenius traces carry a strong, learnable signal for rank
- Accuracy drops as conductor grows, matching the murmuration plots:
  the gap between rank 0 and rank 1 trace patterns narrows for larger conductors

*Results come from a single random train–test split, so they may vary slightly between runs.*

## Tools
Python (pandas, NumPy, scikit-learn, matplotlib), Google Colab

## How to run
Open `elliptic_curve_rank_prediction.ipynb` in Google Colab and select
**Runtime → Run all**. The notebook downloads the data automatically.

## Acknowledgements
Completed as part of the Inspirit AI program (June 2025), mentored by William DeGroot.
