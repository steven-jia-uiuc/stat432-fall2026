---
name: validate-random-forest
description: Fit, tune and audit random forest classifiers with fixed validation folds. Use for paired predictor comparisons, grouped validation, class-specific errors and freezing a model for a specified prediction target.
---

# Validate a random forest classifier

## Define the comparison

Identify the observation, row ID, outcome, predictors and intended prediction population. Keep reserved tests unopened. Record training-file fingerprint, class order, preprocessing and the **ordered estimator inputs for each predictor set before fitting**. Feature positions affect seeded forests. Preserve a supplied order through transformations, including unchanged features. If only membership is specified, declare the order you use and flag exact replay as uncertain until the original ordered list is available.

Check ID uniqueness, duplicate records, missing values and nonfinite measurements. For each predictor set, count distinct predictor vectors and how many observations share a vector. Include a single-variable set in that audit. Retain distinct observations with equal measurements. Keep eligible IDs paired across comparisons.

## Validate and tune

Reuse supplied folds. Describe who is new in each scheme. Identify which scheme represents the deployment target before inspecting scores. If creating splits, use stratification, grouping or temporal order as appropriate. In grouped validation, assert that fitting and validation groups are disjoint at both nested levels. A check proving that every group belongs to a single stored fold, combined with assertions that both levels split on whole folds, is equivalent. Record fold sizes and class counts. Exclude IDs, outcomes, fold numbers and unavailable features. Fit imputation and encoding on fitting rows. Numeric features may retain their scales.

Prespecify the metric, aggregation, feasible grid, seed, tie order and any numerical tie tolerance. Record tree count, criterion, bootstrap and class weights. Tune each predictor set inside each outer fitting split. Save the fold IDs, candidate settings and unrounded inner scores. For equally weighted classes, macro-F1 with a fixed class list and a stated undefined-score rule is suitable. A default is the unweighted mean across inner folds, breaking ties by larger minimum leaf size, then fewer candidate predictors. Refit each winner on the outer fitting rows and predict its held-out IDs.

## Audit and freeze

Require one outer prediction per eligible ID, scheme and predictor set for ordinary K-fold validation. Recompute pooled metrics from confusion counts (true classes in rows). Show fold-specific scores separately from pooled scores. For grouped folds, name the largest held-out groups and their sizes alongside the fold scores. Report the numerator, actual-class denominator and rate for each directional error of interest. State the subtraction order for paired changes.

Use the target-matched scheme for final tuning and freezing. Other schemes remain comparisons unless separate locks were requested. Recompute candidate means from saved training-fold scores. Fit each requested winner on the full training set. Label the selection score as a tuning result. Save the preprocessing, ordered predictors, parameters, seed and package versions. Reload each artifact, check predictions on a training sample, and record any decisions the study design left open.
