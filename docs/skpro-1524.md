# skpro #1524: ISJ bandwidth too small and dependent on units

- Pull request: https://github.com/sktime/skpro/pull/1524
- Issue: https://github.com/sktime/skpro/issues/1523

## Bug

A bandwidth says how much to smooth when estimating a density from data. `bw_isj_1d` computes it with the
improved Sheather-Jones method (ISJ). For normal data, where the best value is known, the result was 2 to 3
times too small. Measuring the same data in other units also changed the result.

## Root cause

The method puts the data on a grid that is wider than the data, solves an equation there, and converts the
solution back to data units.

1. The solution is a fraction of the grid length, but was multiplied by the range of the data.
2. The sample size is limited to 1050 to choose a starting interval for the solver. The limited value was
   then also used in the equation.
3. The grid was extended by at least 6 units on each side, whatever the units of the data are.

## Fix

Multiply by the grid length, use the limited sample size only for the starting interval, and extend the grid
relative to the data. The data is also shifted to start at 0, to avoid rounding errors in the grid.

| normal data | optimum | before | after |
|---|---|---|---|
| n = 1000 | 0.266 | 0.095 | 0.273 |
| n = 10000 | 0.168 | 0.112 | 0.171 |

## Test

The bandwidth is within 10% of the known optimum for normal data, scales with the data, and does not change
if the data is shifted. All 7 cases fail without the fix.
