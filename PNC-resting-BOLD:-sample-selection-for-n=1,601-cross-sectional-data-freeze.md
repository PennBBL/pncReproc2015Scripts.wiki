(Repository current as of commit 84ddaf7)

# Selection of the final sample for resting BOLD data: metrics for assessment of image quality
As part of the processing procedure for resting BOLD imaging data, the quality of all acquired images was assessed according to a number of metrics. For each of five quality metrics, a minimal inclusion threshold was established. Subjects that failed to meet this threshold were omitted from the final sample.

The final tabulation of quality values and the dictionary are located here:
```
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/restbold/n1601_RestQAData.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/restbold/restQADataDictionary.csv
```
Reasons for exclusion/metrics of quality included (thresholds in parentheses):
* __A.__ resting data not acquired
* __B.__ Voxelwise coverage (>0 inclusion points not covered)
* __C.__ Number of frames with motion exceeding 0.25mm (> 20 frames)
* __D.__ Mean relative RMS displacement (> 0.2 mm framewise)

The table of exclusions follows. The left-hand column indicates the number of subjects flagged for each set of exclusion criteria.

```
n      FLAGS
-----------------
1102   [No flags]
204    A
21     B
45     C
7      D
193    CD
29     BCD
```
In summary, the total sample size was __n = 1102__ with voxelwise exclusion applied and __n = 1123__ without applying voxelwise exclusion (criterion __B__).

Quality variables were aggregated by the [resting quality assessment script, located here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/restbold/quality/restQA2):
`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/restbold/quality/restQA2`

More extensive documentation for each specific inclusion criterion follows.

#### Voxelwise coverage

Voxelwise coverage was assessed on the basis of point-by-point exclusion. First, a number of _inclusion points_ were selected on the basis of their proximity to regions of poor coverage or signal dropout. Next, a mask containing these inclusion points was generated:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/restbold/n1601_RestCoverageMask.nii.gz`

For each subject, the fraction of inclusion points covered by the subject's brain mask was then computed:

```
/data/joy/BBL/applications/xcpEngine/utils/coverMask.R \
   -i /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/restbold/quality/REST_STD_MASKS.csv \
   -m /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/restbold/quality/CATMASKS_PROB-mask.nii.gz
```

Subjects whose masks did not cover all inclusion points were then flagged for exclusion from the sample.

#### Relative RMS displacement

Subject movement was assessed on the basis of outputs from the [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) motion realignment procedure (Jenkinson et al., 2002). Two criteria for sample inclusion were obtained from the MCFLIRT output. The _mean relative displacement_ indicates the average volume-to-volume motion of the subject according to the root-mean-square metric. The _number of motion spikes_ indicates the number of single frames with relative motion in excess of 0.25mm according to the root-mean-square metric. For the purposes of resting sample inclusion, hard thresholds were established at 0.2mm for mean relative RMS displacement and 20 frames for number of spikes. Aggregation of motion variables and application of exclusion criteria were handled by [a helper script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/restbold/quality/restQA_assembleVars.R):

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/restbold/quality/restQA_assembleVars.R`