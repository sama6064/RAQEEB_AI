# RAQEEB

Per-drug prediction of chemotherapy dose delays and modifications in triple-negative breast cancer (CALGB 40603).

Code for the paper *Drug-Specific Prediction of Chemotherapy Dose Delays and Modifications in Triple-Negative Breast Cancer: An Exploratory Analysis of CALGB 40603 Trial Data* (MASTER 2027, paper 236).

October 6 University, Faculty of Computer Science and Information Systems, Artificial Intelligence Program. Supervised by Dr. Reeham Hussein Gabr.

## Adverse-event features and the landmark

Adverse events in CALGB 40603 are recorded **per reporting period**, not per day: `aestart` and `aeend` are the first and last day of the period, and the form carries the worst grade observed over that whole period. A record is therefore informative only once its period has closed, and a fixed 7-, 14- or 21-day window on `aestart` would admit information from much later (of the 2,743 records whose period began by day 7, only 7 had closed by then, at a median end of day 45).

Features here use only the records whose reporting period had **ended** by a per-drug landmark:

| Agent | Landmark | Timing |
|---|---|---|
| Doxorubicin, cyclophosphamide | day 84 | precedes the first AC dose under the protocol schedule (12 weekly paclitaxel doses, then AC) |
| Paclitaxel, carboplatin, bevacizumab | end of the patient's own first reporting period (median day 46, IQR 43-50) | these agents start in week 1 |

The dose delay and modification counts (`<drug>_ndelays`, `<drug>_nmods`) carry **no dates**. For paclitaxel, carboplatin and bevacizumab it is therefore not possible to establish that the outcome followed the features, and those estimates are reported in the paper as associations rather than predictions. For the two AC agents the landmark precedes AC under the protocol schedule, which reduces but does not eliminate the concern, since dose dates are unavailable and 148 of 399 doxorubicin patients received fewer than 12 paclitaxel doses. For 10 of the 399 a reporting period that the landmark uses begins after weekly paclitaxel had ended, so AC had probably already begun. The notebook reports that check and two sensitivity analyses: restricting to patients with at least 10, 11 or 12 paclitaxel doses, and capping each patient's landmark at 7 days per paclitaxel dose received. Neither changes the result (AUC 0.660 to 0.659 for doxorubicin, 0.646 to 0.645 for cyclophosphamide).

## Data

The data are not included. Request access to CALGB 40603 from [Project Data Sphere](https://www.projectdatasphere.org) and place `treated2.csv` and `aeclean.csv` next to the notebook. They are used as distributed, without changes.

## Run

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute RAQEEB.ipynb
```

Takes about an hour on 2 CPU cores. Seeds are fixed (42 and 1, 7, 42, 123, 2024), so the results match the paper.

## Outputs

| File | Contents |
|---|---|
| `results.json` | every number reported in the paper. Running the notebook in full also writes keys for the development experiments, which the four-page paper does not report |
| `Table_I_fully_nested.csv` | Table I: fully nested out-of-fold performance by drug, with the baseline-variables-only comparator |
| `Table_S2_youden_operating_point.csv` | recall, specificity and precision at the Youden operating point |
