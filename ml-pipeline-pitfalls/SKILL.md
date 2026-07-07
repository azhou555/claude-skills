---
name: ml-pipeline-pitfalls
description: >-
  Non-obvious data/ML pipeline bugs that produce a working-looking model
  with no error: data leakage via preprocessing fit before the split,
  incomplete random seeding, silent NaN propagation, and pandas
  chained-indexing no-ops. Use when writing a training pipeline,
  preprocessing/feature engineering code, or pandas data transformations.
  Not for general Python syntax or basic pandas API questions.
---

# ML & Data Pipeline Pitfalls

These bugs don't crash — they produce a model or dataset that looks fine and is quietly wrong.

## Data leakage via preprocessing fit before the split

**Wrong:** Fitting a scaler/encoder/imputer (`scaler.fit(X)`) on the full dataset, then splitting into train/test.

**Right:** Split first, then `fit` the preprocessor on the training data only, and `transform` (not `fit_transform`) the test data with those training-derived parameters.

**Why:** Fitting on the full dataset lets statistics from the test set (its mean, variance, category values) leak into the transformation applied to training data. The model gets evaluated on a test set whose distribution it partially "saw" during preprocessing, producing an optimistic metric that won't hold on genuinely new data — and there's no error, just a number that's wrong in the reassuring direction.

## Incomplete random seeding

**Wrong:** Seeding one RNG (e.g. `numpy.random.seed(42)`) and assuming the whole pipeline is now reproducible.

**Right:** Seed every source of randomness actually in use — the framework's RNG (`torch.manual_seed`, `tf.random.set_seed`), Python's `random.seed`, and anything that shuffles data (`DataLoader(shuffle=True)`'s generator, `train_test_split`'s `random_state`).

**Why:** A pipeline touches more RNGs than the one you remembered to seed — the data loader, the framework, and stdlib `random` are usually independent streams. "Reproducible" runs that still vary between executions are almost always missing one of these, and the bug only shows up as unexplained run-to-run variance in results, not as an error.

## Silent NaN propagation

**Wrong:** A division, a join with mismatched keys, or a log of a non-positive number produces `NaN` somewhere mid-pipeline, and nothing checks for it before it reaches a loss function or metric.

**Right:** Assert/validate for NaNs at pipeline boundaries — after joins, after feature engineering steps, before training — rather than only at the very end.

**Why:** Many downstream operations (mean, loss functions, several model implementations) propagate NaN silently rather than erroring — a `NaN` metric or a training loss that goes to `NaN` after many steps often traces back to one bad row introduced far earlier, and without boundary checks the search for it starts at the wrong end of the pipeline.

## Pandas chained indexing that silently no-ops

**Wrong:** `df[df.x > 0]['y'] = 1` — a filter followed by an assignment on the result.

**Right:** `df.loc[df.x > 0, 'y'] = 1` — a single indexing operation.

**Why:** `df[df.x > 0]` may return a copy, not a view, depending on pandas' internal decision — so the subsequent `['y'] = 1` can silently modify a temporary copy that's immediately discarded, leaving the original `df` completely unchanged. Pandas sometimes warns (`SettingWithCopyWarning`) but not always, so code that "works" in one case can be a silent no-op in another with the same syntax.
