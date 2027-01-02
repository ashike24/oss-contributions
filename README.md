# Open-source contributions

My pull requests to the sktime ecosystem and shap, with a short explanation of each bug.
The contributions are made with AI assistance (Claude Code), which is disclosed in each pull request.

| # | Repo | PR | Issue | Summary | Status |
|---|---|---|---|---|---|
| 1 | sktime/sktime | [#12578](https://github.com/sktime/sktime/pull/12578) | [#12577](https://github.com/sktime/sktime/issues/12577) | `TSFeaturesTransformer` used the wrong seasonal period | Open, waiting for review and CI approval |
| 2 | shap/shap | [#5483](https://github.com/shap/shap/pull/5483) | [#5482](https://github.com/shap/shap/issues/5482) | `Composite` masker gave every submasker the first one's input | Open, waiting for review and CI approval |
| 3 | sktime/pytorch-forecasting | [#2661](https://github.com/sktime/pytorch-forecasting/pull/2661) | [#2660](https://github.com/sktime/pytorch-forecasting/issues/2660) | `PatchTST_v2` ignored the target history | Open, waiting for review; CI failing on macOS only |
| 4 | sktime/skpro | [#1514](https://github.com/sktime/skpro/pull/1514) | [#1513](https://github.com/sktime/skpro/issues/1513) | `MOMFitter` did not match the variance | Open, review feedback addressed; waiting for review and CI approval |
| 5 | pykalman/pykalman | [#229](https://github.com/pykalman/pykalman/pull/229) | [#228](https://github.com/pykalman/pykalman/issues/228) | `KalmanFilter.sample` ignored covariances that change over time | Open, waiting for review and CI approval |
| 6 | sktime/sktime | [#12593](https://github.com/sktime/sktime/pull/12593) | [#12592](https://github.com/sktime/sktime/issues/12592) | `ThetaForecaster` forecasts were shifted by one step of the drift | Open, review feedback addressed; waiting for review and CI approval |
| 7 | sktime/skpro | [#1524](https://github.com/sktime/skpro/pull/1524) | [#1523](https://github.com/sktime/skpro/issues/1523) | `bw_isj_1d` bandwidth was too small and depended on the units of the data | Open, approved by a maintainer; CI running, macOS jobs still queued |
| 8 | shap/shap | [#5508](https://github.com/shap/shap/pull/5508) | [#5507](https://github.com/shap/shap/issues/5507) | PyTorch `GradientExplainer` ignored the background when explaining a layer | Open, review feedback addressed; waiting for review and CI approval |
| 9 | sktime/pytorch-forecasting | [#2680](https://github.com/sktime/pytorch-forecasting/pull/2680) | [#2679](https://github.com/sktime/pytorch-forecasting/issues/2679) | `Samformer` forecasts were not transformed back to the scale of the data | Open, a reviewer asked about the size of the test; CI failing on macOS only |
| 10 | shap/shap | [#5533](https://github.com/shap/shap/pull/5533) | [#5532](https://github.com/shap/shap/issues/5532) | `output_rank_order="max_abs"` explained the smallest outputs instead of the largest (TensorFlow) | Open, waiting for review and CI approval |
| 11 | sktime/sktime | [#12740](https://github.com/sktime/sktime/pull/12740) | [#12739](https://github.com/sktime/sktime/issues/12739) | `MCRecursiveProbaReductionForecaster` ignored new data after `update` | Open, waiting for review and CI approval |

Status as of 2027-01-01. Each pull request is explained in [docs](docs).
