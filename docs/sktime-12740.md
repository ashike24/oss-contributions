# sktime #12740: forecasts ignore new data after update

- Pull request: https://github.com/sktime/sktime/pull/12740
- Issue: https://github.com/sktime/sktime/issues/12739

## Bug

`MCRecursiveProbaReductionForecaster` predicts the next value from the last few values. With `update`, a user can
pass new observations without training the model again. The forecasts then had new dates, but were still computed
from the old values. There was no error.

## Root cause

The class has two parent classes, and both define `_update`. One appends the new data to the stored history, the
other one does not. Python uses the method of the parent that is listed first, and that was the wrong one. The
related forecasters list the parents in the other order, so they were not affected. The bug appeared when sktime
stopped storing the data in the base class (version 1.2.0).

## Fix

The class now has its own `_update`, which appends the new data to the history.
