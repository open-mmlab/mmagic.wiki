## Contribution guidelines in MMCV

## How to make pull requests for MMEditing 

We refer uses to the documentation of MMCV.

[English Version](https://mmcv.readthedocs.io/en/latest/community/pr.html) | [Chinese Version](https://mmcv.readthedocs.io/zh_CN/latest/community/pr.html)

## How to pass all checks

### Pass linting

#### Configure pre-commit hooks

## Check List 

1. Remember to add some docstring if you have modified the argument list of a function. 
1. Remember to some docs, if you have modified some command line tools.

# General

[OpenMMLab contribution guidelines](https://github.com/open-mmlab/mmcv/blob/master/CONTRIBUTING.md)

# Windows compatibility

Please make sure paths are compatible with Windows.

Please use fix-length data type as `np.int64`, `np.int32` instead of platform-dependent ones as `np.long` or `np.int`

# Tags for PR
