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

## Review feedback

- With an unsigned integer horizon, e.g. `uint32`, the forecast at the cutoff was wrong by many orders of
  magnitude, because subtracting 1 from an unsigned 0 wraps around. The horizon is now cast to `int64` first,
  and a test compares both kinds of horizon.
- With a horizon of time differences, e.g. `TimedeltaIndex(["1D"])`, this cast returned nanoseconds instead of
  the number of periods. Before, such a horizon raised an error. It is now converted to periods, with a test.
- After `update(..., update_params=False)`, the drift and the exponential smoothing use data of different
  length. For future dates this was already the case before the fix, by the same amount, so it was left alone.
