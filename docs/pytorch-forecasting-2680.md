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

Mean absolute validation error on 10 sine series without noise, with levels from 100 to 1000, after 10 epochs
of training on the unscaled data:

| | error |
|---|---|
| with RevIN, before | 795 |
| with RevIN, after | 0.03 |
| without RevIN (not changed) | 7.3 |

This is a toy example that shows the effect, not a benchmark.

## Test

Shift and scale the past values, and check that the forecast is shifted and scaled in the same way. Checked with
and without covariates, for a point forecast and for quantiles. All four cases fail without the fix. The existing
tests only checked the shape of the forecast and that training runs.

## Review feedback

- A reviewer found the test too long for a small change. It is now one short case with the same check, and it still
  fails without the fix.
