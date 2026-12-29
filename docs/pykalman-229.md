# pykalman #229: sample ignores covariances that change over time

- Pull request: https://github.com/pykalman/pykalman/pull/229
- Issue: https://github.com/pykalman/pykalman/issues/228

## Bug

A Kalman filter model can have a different noise level, or covariance, at each time step. `sample` used the
covariance of the first step for all steps, without an error.

## Root cause

In the first pass of the loop, the matrix for that step was stored under the same name as the list of all
matrices. The list was lost, so all later steps used the first matrix.

## Fix

Store the matrix for the current step under its own name.

## Test

The covariance is zero except in one step, so noise has to appear in exactly that step. The test runs for 3
filter classes, and fails for all of them without the fix.
