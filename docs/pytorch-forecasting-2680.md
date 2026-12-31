# pytorch-forecasting #2680: Samformer forecasts are not on the scale of the data

- Pull request: https://github.com/sktime/pytorch-forecasting/pull/2680
- Issue: https://github.com/sktime/pytorch-forecasting/issues/2679

## Bug

`Samformer` forecasts a time series with a small transformer. By default it returned the same forecast for a
series around 0, for the same series around 1000, and for the same series with 50 times the amplitude.

## Root cause

The model uses "reversible instance normalization" (RevIN). It has two steps: subtract the mean of the input
window and divide by its standard deviation, and after the forecast, multiply and add them back. This makes
it easier to learn from series with different levels. The code did the first step, but not the second.

## Fix

Do the second step after the last layer. These are two lines, and the authors' own implementation does the same.
