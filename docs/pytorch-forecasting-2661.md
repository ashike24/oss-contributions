# pytorch-forecasting #2661: PatchTST_v2 ignores the target history

- Pull request: https://github.com/sktime/pytorch-forecasting/pull/2661
- Issue: https://github.com/sktime/pytorch-forecasting/issues/2660

## Bug

The forecasting model `PatchTST_v2` trained and predicted with zeros in place of the past values of the
target, without an error.

## Root cause

The model asked for `encoder_target`, the name used in version 1 of the package. In version 2 it is called
`target_past`. The lookup had zeros as default, which hid the mistake.

## Fix

Read `target_past`, without a default.

## Test

Only the target history is changed, and the forecast has to change as well. This fails without the fix.
