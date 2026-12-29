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
