###QA Process

We flagged 297 subjects based on five categories:

* __A.__ n-back data not acquired (We acquired 1503)
* __B.__ Voxelwise coverage (>0 inclusion points not covered)
* __C.__ Mean activation (+/- 2SD in an _a posteriori_ map of the executive network, combined with qualitative visual inspection)
* __D.__ Maximum relative RMS displacement (> 6 mm framewise)
* __E.__ Mean relative RMS displacement (> 0.5 mm framewise)

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/n1601_idemo_AssembleQA.R) used to do this. 

This is the path to the output QA: `/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/idemo/n1601_idemo_FinalQA.csv`

The data dictionary can be found here: `/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/idemo/n1601_idemo_FinalQA_Dictionary.txt`

In summary, the total sample size was __n = 1304__ 
Quality variables were aggregated by the [a quality assessment integration script, modified from the n-back and located here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/n1601_idemo_AssembleQA.R):
`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/n1601_idemo_AssembleQA.R`

More extensive documentation for each specific inclusion criterion follows.

#### Voxelwise coverage

Voxelwise coverage was assessed on the basis of point-by-point exclusion. First, a number of _inclusion points_ were selected on the basis of their proximity to regions of poor coverage or signal dropout. Next, a mask containing these inclusion points was generated:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/idemo/n1601_CoverageMask.nii.gz`

For each subject, the fraction of inclusion points covered by the subject's brain mask was then computed using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/calculateCoverageUsingInclusionPoints.R):

```
/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/calculateCoverageUsingInclusionPoints.R
```

Subjects whose masks did not cover all inclusion points were then flagged for exclusion from the sample.

#### Mean activation

Mean activation was assessed on the basis of activation differences between the _task_ conditions, computed within a data-driven group-level mask. Prior work has demonstrated that increased WM load during the n-back task reliably correlates with activation in executive systems, including the fronto-parietal and cingulo-opercular control networks ([Ragland et al., 2002](http://www.ncbi.nlm.nih.gov/pubmed/12146684)).

The single-subject contrasts corresponding to the _task_ were concatenated, and a [one-sample t-test](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/OneSampletTest_idemoMeanActivation.R) was performed to identify regions of consistent WM-related activation:

`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/OneSampletTest_idemoMeanActivation.R`

Next, the output t-statistic map was thresholded at a value of 10 and then binarised to produce a map of the cognitive control regions probed by the n-back task. Finally, the mean _task_ value within the cognitive-control mask was [computed](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/calculateMeanActivationinMask_idemo_n1601.R) for each subject.

`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/n1601_idemo_generateQAfiles.sh`

Subjects whose _task_ activation fell outside of 2 standard deviations of the group mean were flagged.

#### Relative RMS displacement

Subject movement was assessed on the basis of outputs from the [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) motion realignment procedure (Jenkinson et al., 2002). Two criteria for sample inclusion were obtained from the MCFLIRT output. The _mean relative displacement_ indicates the average volume-to-volume motion of the subject according to the root-mean-square metric. The [_maximum relative displacement_](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/quality/maxRelDisp.R) indicates the maximum single-volume motion of the subject according to the root-mean-square metric. For the purposes of n-back sample inclusion, hard thresholds were established at 0.5mm for mean relative RMS displacement and 6mm for maximum relative RMS displacement. Aggregation of motion variables and application of exclusion criteria were handled by [a script for meanRMS](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/n1601_idemo_AssembleQA.R) and [a script for MaxRMS]

`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/n1601_idemo_generateQAfiles.sh`
`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/n1601_Calculate_MaxRMS.R`