# Selection of the final sample for fractal n-back BOLD data: metrics for assessment of image quality
As part of the processing procedure for fractal n-back BOLD imaging data, the quality of all acquired images was assessed according to a number of metrics. For each of seven quality metrics, a minimal inclusion threshold was established. Subjects that failed to meet this threshold were omitted from the final sample.

Reasons for exclusion/metrics of quality included (thresholds in parentheses):
* __A.__ n-back data not acquired
* __B.__ 0-back performance (< 2SD)
* __C.__ Behavioural data acquisition (incomplete)
* __D.__ Voxelwise coverage (>0 inclusion points not covered)
* __E.__ Mean activation (+/- 2SD in an _a posteriori_ map of the executive network, combined with qualitative visual inspection)
* __F.__ Maximum relative RMS displacement (> 6 mm framewise)
* __G.__ Mean relative RMS displacement (> 0.5 mm framewise)

The table of exclusions follows. The left-hand column indicates the number of subjects flagged for each set of exclusion criteria.

```
n      FLAGS
-----------------
1259   [No flags]
140    A
17     G
16     F
29     FG
6      E
9      EFG
46     D
2      DG
2      DF
6      DFG
1      DEF
2      DEFG
1      CEFG
60     B
2      BF
2      BFG
1      BDFG
```
In summary, the total sample size was __n = 1259__ with voxelwise exclusion applied and __n = 1305__ without applying voxelwise exclusion (criterion __D__).

Quality variables were aggregated by the n-back quality assessment script, located here:
`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/nbackQA2`

More extensive documentation for each specific inclusion criterion follows.

#### 0-back performance and behavioural data acquisition

Performance on the 0-back resulted in exclusion if the subject's score was under 2 standard deviations below the mean score. Furthermore, one subject did not have a complete behavioural dataset and was consequently excluded. These exclusionary criteria was obtained from the deprecated first-timepoint PNC data release:

`/data/joy/BBL/studies/pnc/subjectData/n1601_go1_datarel_020716.csv`

#### Voxelwise coverage

Voxelwise coverage was assessed on the basis of point-by-point exclusion. First, a number of _inclusion points_ were selected on the basis of their proximity to regions of poor coverage or signal dropout. Next, a mask containing these inclusion points was generated:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/CATMASKS_PROB-mask.nii.gz`

For each subject, the fraction of inclusion points covered by the subject's brain mask was then computed:

```
/data/joy/BBL/applications/xcpEngine/utils/coverMask.R \
   -i /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/NBACK_STD_MASKS.csv  \
   -m /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/CATMASKS_PROB-mask.nii.gz
```

Subjects whose masks did not cover all inclusion points were then flagged for exclusion from the sample.

#### Mean activation

Mean activation was assessed on the basis of activation differences between the _2-back_ and _0-back_ conditions, computed within a data-driven group-level mask. Prior work has demonstrated that increased WM load during the n-back task reliably correlates with activation in executive systems, including the fronto-parietal and cingulo-opercular control networks ([Ragland et al., 2002](http://www.ncbi.nlm.nih.gov/pubmed/12146684)).

The single-subject contrasts corresponding to the _2-back > 0-back WM load_ were concatenated, and a one-sample t-test was performed to identify regions of consistent WM-related activation:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/oneSampleT.R`

Next, the output t-statistic map was thresholded at a value of 10 and then binarised to produce a map of the cognitive control regions probed by the n-back task.

`fslmaths /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/tstatSigchangeNback.nii.gz -thr 10 -bin tstatSigchangeNbackThr.nii.gz`

Finally, the mean _2-back > 0-back_ value within the cognitive-control mask was computed for each subject.

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/computeMeanActivation.R`

Subjects whose _2-back > 0-back_ activation fell outside of 2 standard deviations of the group mean were flagged for individual inspection. A subsequent round of qualitative inspection was used to identify nonspecific activation patterns, major edge artefacts, and other indications for exclusion.

#### Relative RMS displacement

Subject movement was assessed on the basis of outputs from the [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) motion realignment procedure (Jenkinson et al., 2002). Two criteria for sample inclusion were obtained from the MCFLIRT output. The _mean relative displacement_ indicates the average volume-to-volume motion of the subject according to the root-mean-square metric. The _maximum relative displacement_ indicates the maximum single-volume motion of the subject according to the root-mean-square metric. For the purposes of n-back sample inclusion, hard thresholds were established at 0.5mm for mean relative RMS displacement and 6mm for maximum relative RMS displacement. Aggregation of motion variables and application of exclusion criteria were handled by the primary quality assessment script:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/nbackQA2`