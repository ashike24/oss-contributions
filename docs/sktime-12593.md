# sktime #12593: ThetaForecaster forecasts shifted by one step

- Pull request: https://github.com/sktime/sktime/pull/12593
- Issue: https://github.com/sktime/sktime/issues/12592

## Bug

The point forecasts of `ThetaForecaster` were off by one step of the trend component, the drift. For dates in
the training data, the error grew the further back the date was.

## Root cause

For a forecast `h` steps ahead, the formula counts the drift as `h - 1` steps plus a term that already
contains the first step. The code used `h`, so one step was counted twice.

## Fix

Use `h - 1` for future dates. For past dates, use 0 and the number of observations that were available at
that point.

## Test

The forecast is compared with the original definition of the method, for past and future dates and three
smoothing levels. All three cases fail without the fix.
