# Marketing Mix Model calibrated with a geo experiment

How much revenue does each ad channel really add? This project answers that for Search, Performance Max and Meta using 156 weeks of data, then uses a geo holdout test to steady the least certain channel.

This is a personal portfolio project. See [Limits](#limits) for notes on the data.

## Result

| Channel | Incremental ROAS | 95% range | What I would do |
|---|---|---|---|
| Search | 2.19 | 1.64 to 2.83 | Test a small budget increase |
| PMax | 1.84 | 0.55 to 3.24 | Too uncertain to act on; run a geo test next |
| Meta | 1.17 | 0.90 to 1.45 | Trim slightly and keep measuring |

Incremental ROAS is extra revenue per $1 of spend. It is measured on revenue, before margin.

## Why the geo test matters

Without the experiment, Meta's estimate changed a lot depending on how much history the model saw.

| Data used | Meta without geo test | Meta with geo test |
|---|---|---|
| 2 years | 0.65 (0.21 to 1.22) | 0.98 (0.69 to 1.28) |
| 3 years | 1.23 (0.80 to 1.68) | 1.17 (0.90 to 1.45) |

The estimate moved by 0.58 without the test and by 0.19 with it.

## Steps

1. **Baseline:** ordinary regression with adstock, trend, season, holiday and promo controls. R² 0.765. It reproduces an earlier spreadsheet version of the model.
2. **Test on unseen weeks:** trained on weeks 1 to 104 and predicted weeks 105 to 156. Settings were chosen inside the training years only. Test error (MAPE) was 4.11%.
3. **Ridge regression:** tested and did not improve accuracy. The channels are barely correlated (under 0.1), so there was little for it to fix.
4. **Bayesian model (PyMC):** learns carryover for each channel. The geo test result for Meta (1.13, 95% range 0.79 to 1.46) goes in as the prior. Worst r-hat was 1.007.

## Main lesson

A model can predict revenue well and still be unsure which channel caused it. The 4.11% test error looked strong while Meta's estimate was still moving between 0.5 and 1.3. Experiments are what settle that.

## Limits

- The dataset is simulated, so the numbers show the method and not a real business.
- Channel effects are linear. Saturation was explored in the spreadsheet version but could not be pinned down with this data, so these numbers should not be used for large budget changes.
- Only Meta has an experiment behind it. Search and PMax use broad priors.
- The 2-year and 3-year comparison uses overlapping data.
- The geo test ran for 6 weeks, so it may miss some later effect.

## Run it

1. Open `mmm_ridge.ipynb` in Google Colab.
2. Upload `mmm_weekly.csv` to the Files panel.
3. Run `!pip install -q numpyro`, then run all cells. The Bayesian part takes about 4 minutes on free Colab.

## Tools

Python, pandas, statsmodels, scikit-learn, PyMC, NumPyro
