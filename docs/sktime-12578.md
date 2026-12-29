# sktime #12578: wrong seasonal period in TSFeaturesTransformer

- Pull request: https://github.com/sktime/sktime/pull/12578
- Issue: https://github.com/sktime/sktime/issues/12577

## Bug

`TSFeaturesTransformer` has to tell the `tsfeatures` library how long one season is, e.g., 12 for monthly
data. For a monthly `PeriodIndex` it used 1, without a warning. For a `DatetimeIndex` with a frequency such as
`MS`, `ME` or `W-SUN`, it crashed.

## Root cause

Any index other than a `DatetimeIndex` was replaced by a daily one. For a `DatetimeIndex`, the pandas
frequency string was looked up in a table that only knows `H, D, M, Q, W, Y`.

## Fix

Read the frequency from the `PeriodIndex`, and shorten the pandas string to the key in the table before the
lookup.

## Test

The seasonal period is checked for 7 frequencies. 5 of them fail without the fix.
