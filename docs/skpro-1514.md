# skpro #1514: MOMFitter does not match the variance

- Pull request: https://github.com/sktime/skpro/pull/1514
- Issue: https://github.com/sktime/skpro/issues/1513

## Bug

Method of moments means choosing parameters so that mean and variance equal those of the sample. `MOMFitter`
did this for `Normal`, but not for, e.g., `Laplace`, where the standard deviation was too large by a factor
of `sqrt(2)`.

## Root cause

The sample standard deviation was used directly as the scale parameter. For most distributions, the scale
parameter is not the standard deviation.

## Fix

Build the distribution as before, compare its mean and variance with the sample, and correct location and
scale. For location-scale families this is exact in one step. Where it does not work, e.g., for infinite
variance, the previous result is kept.

## Test

Mean and variance match the sample for 6 cases, 5 of which fail without the fix. Further tests cover the cases
where the previous result is kept.

## Review feedback

- Constant data with a fixed scale caused a division by zero. Fixed earlier, with a test.
- If the mean is more than about 10^10 times the standard deviation, rounding of the mean could exceed the
  tolerance, and the variance was not matched. The tolerance now includes the rounding error.
- A distribution instance with `index` and `columns` raised an error, which it did not before the fix. The
  sample moments are now used directly again in this case.
- Distributions that only define `ppf` now show a warning that their moments are approximated. The warning is
  correct, so it was kept.
