# v0.0.4

## Added Features
1. Switched to CircleCI for code testing.

## Bug Fixes
1. Specified `classes` parameter of `TreeClassificationVoter` and `KNNClassificationVoter` to be formatted as `np.asarray`.
2. Relocated the initialization of `lf_` attribute for `UncertaintyForest` to the `fit` function. Allowed `uncertaintyforest_posteriorestimates.ipynb` benchmark to run as intended.
3. Specified new `numpy` version in `requirements.txt` to both resolve version conflicts with `tensorflow` and maintain support for Python 3.6.

## Documentation Fixes
1. Included "Tutorial Guidelines" in `contributing.rst` for better online display.
2. Updated and added badges.

# v0.0.3

## Added Features
1. Added `n_estimators` to LifelongClassificationForests `add_{task, transformer}` functions. This allows each task to have a different number of trees. 
2. Previously, the classes in forest.py used `finite_sample_correction` with the only possible value of `kappa` being 1. We added the ability to set any `kappa`.

## Bug Fixes
1. Previously, the default values of all model parameters to LifelongClassification{Forest, Network} `add_{task, transformer}` functions were None. The value of None indicated to use the default model parameter specified in the instantiation of the LifelongClassification{Forest, Network}. But, this meant that a user would be unable to train a new tree transformer to purity (by setting max_depth = None) unless `default_max_depth` was None. This is an undesirable restriction. So, we changed the default value of all model parameters to LifelongClassification{Forest, Network} `add_{task, transformer}` functions to the string "default" - this indicates to use the default model parameter specified in the instantiation of the LifelongClassification{Forest, Network}.
2. Updated selection of {transformer, voter, decider} data to be without replacement.
3. Previously, we were encountering issues when the voters across bags would output posteriors of different lengths (caused by only training on a subset of the classes). We manually fixed these to ensure that all voters across bags output the same number of classes, by appending 0's to missing classes in the voter posterior estimates.
4. Type checked all inputs X, y to {network, forest}.py classes.
5. Previously, we had a bug that trained deciders on all of the task data (rather than a subset of the data) regardless of `transformer_voter_decider_split`. We fixed this bug to subsample the data when training the decider, if such is specified. 

## Documentation Fixes
1. Previously, many of the docs did not render correctly in Sphinx because they were formatted incorrectly. We fixed this formatting error and now all documentation renders correctly in Sphinx (and thus the web docs).

## Presentation Changes
1. `transformer_voter_decider_split` was changed to `network_construction_proportion` in network.py
2. Minimized documentation and Python Package to only expose well-documented, tested functions that are described in the paper

