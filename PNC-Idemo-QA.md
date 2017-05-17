# Overview

This wiki goes over the quality assurance pipeline for the IDEMO protocol. The IDEMO data were subdivided into two categories: cross-sectional (**n = 1601**) and longitudinal (**n = 2416**). We first ran the quality assurance pipeline on the cross-sectional data and applied the parameters acquired to the longitudinal dataset. We flagged the data based on four different categories: voxelwise coverage, mean activation during task performance, maximum relative displacement, and mean relative displacement. This wiki contains a explanation of each of those categories as well as a breakdown of the number of subjects flagged by each QA variable. Furthermore, this wiki describes the test that was done to assure replicability of the processing pipeline. 

### QA Process

We flagged 293 subjects based on five categories:

* __A.__ idemo data not acquired (We acquired 1503)
* __B.__ Voxelwise coverage (>0 inclusion points not covered)
* __C.__ Mean activation (+/- 2SD in an _a posteriori_ map of task-associated regions, combined with qualitative visual inspection)
* __D.__ Maximum relative RMS displacement (> 6 mm framewise)
* __E.__ Mean relative RMS displacement (> 0.5 mm framewise)

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/n1601_idemo_AssembleQA.R) used to do this. 

This is the path to the output QA: `/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/idemo/n1601_idemo_FinalQA.csv`

The data dictionary can be found here: `/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/idemo/n1601_idemo_FinalQA_Dictionary.txt`

[ @angelgar it doesn't look like these paths are current. . . can you update?]

More extensive documentation for each specific inclusion criterion follows.

The table of exclusions follows. The left-hand column indicates the number of subjects flagged for each set of exclusion criteria.

```
n      FLAGS
-----------------
1308   [No flags]
98    A
51     B
40      C
23     D
16     E
0      BD
2      BE
4     BC
23      DE
7      CE
2     CD
0      BCD
0      BDE
14     CDE
3      BCDE
```
In summary, the total sample size was __n = 1308__ with voxelwise exclusion applied and __n = 1359__ without applying voxelwise exclusion (criterion __B__).
#### Voxelwise coverage

Voxelwise coverage was assessed on the basis of point-by-point exclusion. First, a number of _inclusion points_ were selected on the basis of their proximity to regions of poor coverage or signal dropout. Next, a mask containing these inclusion points was generated:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/idemo/n1601_idemo_coverageMask.nii.gz`

For each subject, the fraction of inclusion points covered by the subject's brain mask was then computed using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/calculateCoverageUsingInclusionPoints.R):

```
/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/calculateCoverageUsingInclusionPoints.R
```

Subjects whose masks did not cover all inclusion points were then flagged for exclusion from the sample.

#### Mean activation

Mean activation was assessed on the basis of activation differences, computed within a data-driven group-level mask of the task vs. baseline contrast.

The single-subject contrasts corresponding to the _task_ were concatenated, and a [one-sample t-test](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/OneSampletTest_idemoMeanActivation.R) was performed to identify regions of consistent WM-related activation:

`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/OneSampletTest_idemoMeanActivation.R`

Next, the output t-statistic map was thresholded at a value of 10 and then binarised to produce a map of the mean task activation. This mask is located here

`/data/joy/BBL/projects/pncReproc2015/idemo/QA/idemoTaskTstatThr10Mask.nii.gz`

Finally, the mean _task_ value within this mask was [computed](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/calculateMeanActivationinMask_idemo_n1601.R) for each subject.

`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/n1601_idemo_generateQAfiles.sh`

Subjects whose _task_ activation fell outside of 2 standard deviations of the group mean were flagged.

#### Relative RMS displacement

Subject movement was assessed on the basis of outputs from the [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) motion realignment procedure (Jenkinson et al., 2002). Two criteria for sample inclusion were obtained from the MCFLIRT output. The _mean relative displacement_ indicates the average volume-to-volume motion of the subject according to the root-mean-square metric. The [_maximum relative displacement_](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/quality/maxRelDisp.R) indicates the maximum single-volume motion of the subject according to the root-mean-square metric. For the purposes of IDEMO sample inclusion, hard thresholds were established at 0.5mm for mean relative RMS displacement and 6mm for maximum relative RMS displacement. Aggregation of motion variables and application of exclusion criteria were handled by [a script for meanRMS](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/QA/n1601_idemo_AssembleQA.R) and [a script for MaxRMS]

`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/n1601_idemo_generateQAfiles.sh`
`/data/joy/BBL/projects/pncReproc2015/idemo/QA/scripts/n1601_Calculate_MaxRMS.R`


# Longitudinal QA Process

The longitudinal data were QA'ed using the pipeline described here above.

We flagged 293 in 1601 sample and extra 80 subjects in the 2,416 longitudinal sample based on five categories:

* __A.__ idemo data not acquired (We acquired 805 + 1503)
* __B.__ Voxelwise coverage (>0 inclusion points not covered)
* __C.__ Mean activation (+/- 2SD in an _a posteriori_ map of the executive network, combined with qualitative visual inspection)
* __D.__ Maximum relative RMS displacement (> 6 mm framewise)
* __E.__ Mean relative RMS displacement (> 0.5 mm framewise)

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/QA/n815_idemo_AssembleQA.R) used to do this. 

This is the path to the output QA: `/data/joy/BBL/projects/pncReproc2015/idemo/goReprocesingWholeSample_2017Mar24/n2416_idemo_FinalQA.csv`

The data dictionary can be found here: `/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/idemo/n1601_idemo_FinalQA_Dictionary.txt`

[ @angelgar : I am confused about these paths above. This is longitudinal QA, why are they in the 1601 directory? and the first path has non-standard naming and is not in the 2416 data freeze].   

More extensive documentation for each specific inclusion criterion can be found in the first section of this wiki.

The table of exclusions follows. The left-hand column indicates the number of subjects flagged for each set of exclusion criteria. The first number represents 1601 and the second is the breakdown for the rest of the sample (n=2,416). 

```
n      FLAGS
-----------------
2043   [No flags]
98 + 10 = 108    A
51 + 35 = 86    B
40 + 17 = 57     C
23  + 7 = 30    D
16 + 4 = 20    E
0 + 0 = 0      BD
2 + 0 = 2     BE
4 + 1 = 5    BC
23 + 6 = 29     DE
7 + 6 = 13     CE
2 + 0 = 2    CD
0 + 0 = 0      BCD
0 + 0 = 0     BDE
14 + 3 = 17    CDE
3 + 1 = 4     BCDE

```
In summary, the total sample size was __n = 2043__ with voxelwise exclusion applied and __n = 1359 + 770 = 2129__ without applying voxelwise exclusion (criterion __B__).

[ @angelgar: why do you have a "1359 + 770" without voxelwise, but not a similar syntax for voxelwise?  Would make parallel and again clarify what the "+" denotes. I follow you but likely to confuse others]


## Assessment of reproducibility

In order to evaluate processing reproducibility, the IDEMO analysis was replicated for a subsample of 20 subjects, at least 10 of which were selected from the longitudinal sample. The cohort list and design file for replication are detailed below:

```
/data/joy/BBL/projects/pncReproc2015/idemo/goReprocessReplication_201704/replicaDesign.dsn
/data/joy/BBL/projects/pncReproc2015/idemo/goReprocessReplication_201704/replicaCohort.csv
```

Replication was assessed by a simple command-line comparison of voxelwise and ROI-wise pipeline outputs, which was sufficient to establish identity between the original and reproduced data. The code for this assessment is printed below.

```
for s in $subs
   do
   echo $s
   fslcc /data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610_replica/${s}/task/sigchange/*_cope14* /data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610/${s}/task/sigchange/*_cope14*
   diff /data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610_replica/${s}/roiquant/GordonPNC/*cope14* /data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610/${s}/roiquant/GordonPNC/*cope14*
done
```