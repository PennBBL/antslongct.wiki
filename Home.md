Welcome to the ANTsLongCT wiki! ANTsLongCT adapts [ANTs Longitudinal Cortical Thickness](https://github.com/ANTsX/ANTs/blob/master/Scripts/antsLongitudinalCorticalThickness.sh) to include custom priors and a deep learning algorithm for cortical thickness calculation. It completes four main steps:

1. Warps: Computes composite warps from session to group template space
2. Segmentation: Runs [Atropos](https://github.com/ANTsX/ANTs/blob/master/Scripts/antsAtroposN4.sh) on the single subject template (SST) and then the session image
3. Thickness: Computes the cortical thickness image using [Kelly Kapowski](https://antspy.readthedocs.io/en/latest/_modules/ants/segmentation/kelly_kapowski.html)
4. Quantification: Calculates volume, cortical thickness and GMD in each of the DKT labels