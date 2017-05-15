(Repository current as of commit fbbf110)

# Selection of the final sample for fractal n-back BOLD data: metrics for assessment of image quality
As part of the processing procedure for fractal n-back BOLD imaging data, the quality of all acquired images was assessed according to a number of metrics. For each of five quality metrics, a minimal inclusion threshold was established. Subjects that failed to meet this threshold were omitted from the final sample.

The final tabulation of quality values and the dictionary are located here:
```
(CROSS-SECTIONAL)
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/nback/n1601_NbackQAData.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/nback/nbackQADataDictionary.csv
(LONGITUDINAL)

/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/nback/n2416_NbackQAData.csv
/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/nback/nbackQADataDictionary.csv
```
Reasons for exclusion/metrics of quality included (thresholds in parentheses):
* __A.__ n-back data not acquired
* __B.__ Voxelwise coverage (>0 inclusion points not covered)
* __C.__ Mean activation (+/- 2SD in an _a posteriori_ map of the executive network, combined with qualitative visual inspection)
* __D.__ Maximum relative RMS displacement (> 6 mm framewise)
* __E.__ Mean relative RMS displacement (> 0.5 mm framewise)

The tables of exclusions follow. The left-hand column indicates the number of subjects flagged for each set of exclusion criteria.

```
CROSS-SECTIONAL SAMPLE (n = 1601)
n      FLAGS
-----------------
1340   [No flags]
139    A
26     B
6      C
20     D
18     E
1      BE
1      CD
25     DE
13     BDE
11     CDE
1      BCDE
```
In summary, the total cross-sectional sample size was __n = 1340__ with voxelwise exclusion applied and __n = 1366__ without applying voxelwise exclusion (criterion __B__).

```
LONGITUDINAL SAMPLE (n = 2416)
n      FLAGS
-----------------
2104   [No flags]
154    A
39     B
10     C
24     D
23     E
3      BE
1      CD
27     DE
19     BDE
11     CDE
1      BCDE
```
In summary, the total longitudinal sample size was __n = 2104__ with voxelwise exclusion applied and __n = 2143__ without applying voxelwise exclusion (criterion __B__).

Quality variables were aggregated by the [n-back quality assessment script, located here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/quality/nbackQA2):
`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/nbackQA2`

More extensive documentation for each specific inclusion criterion follows.

#### Voxelwise coverage

Voxelwise coverage was assessed on the basis of point-by-point exclusion. First, a number of _inclusion points_ were selected on the basis of their proximity to regions of poor coverage or signal dropout. Next, a mask containing these inclusion points was generated:

```
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/nback/n1601_NbackCoverageMask.nii.gz (CROSS-SECTIONAL)
/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/nback/n2416_NbackCoverageMask.nii.gz (LONGITUDINAL)
```

For each subject, the fraction of inclusion points covered by the subject's brain mask was then computed as in the primary QA script above.

Subjects whose masks did not cover all inclusion points were then flagged for exclusion from the sample.

#### Mean activation

Mean activation was assessed on the basis of activation differences between the _2-back_ and _0-back_ conditions, computed within a data-driven group-level mask. Prior work has demonstrated that increased WM load during the n-back task reliably correlates with activation in executive systems, including the fronto-parietal and cingulo-opercular control networks ([Ragland et al., 2002](http://www.ncbi.nlm.nih.gov/pubmed/12146684)).

The single-subject contrasts corresponding to the _2-back > 0-back WM load_ were concatenated, and a [one-sample t-test](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/quality/oneSampleT.R) was performed to identify regions of consistent WM-related activation:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/oneSampleT.R`

Next, the output t-statistic map was thresholded at a value of 10 and then binarised to produce a map of the cognitive control regions probed by the n-back task.

`fslmaths /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/tstatSigchangeNback.nii.gz -thr 10 -bin tstatSigchangeNbackThr.nii.gz`

Finally, the mean _2-back > 0-back_ value within the cognitive-control mask was [computed](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/quality/computeMeanActivation.R) for each subject.

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/computeMeanActivation.R`

Subjects whose _2-back > 0-back_ activation fell outside of 2 standard deviations of the group mean were flagged for individual inspection. A subsequent round of qualitative inspection was used to identify nonspecific activation patterns, major edge artefacts, and other indications for exclusion.

#### Relative RMS displacement

Subject movement was assessed on the basis of outputs from the [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) motion realignment procedure (Jenkinson et al., 2002). Two criteria for sample inclusion were obtained from the MCFLIRT output. The _mean relative displacement_ indicates the average volume-to-volume motion of the subject according to the root-mean-square metric. The [_maximum relative displacement_](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/quality/maxRelDisp.R) indicates the maximum single-volume motion of the subject according to the root-mean-square metric. For the purposes of n-back sample inclusion, hard thresholds were established at 0.5mm for mean relative RMS displacement and 6mm for maximum relative RMS displacement. Aggregation of motion variables and application of exclusion criteria were handled by [a helper script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/quality/nbackQA_assembleVars.R):

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/quality/nbackQA_assembleVars.R`

#### Regression testing

In order to ensure the replicability of n-back processing outputs, a subsample of 27 subjects was selected at random from among the members of the n-back cohort that were not flagged on the basis of image quality. Next, the full processing pipeline was repeated for these 27 subjects. Voxelwise and ROI-wise values for the 2-back>0-back contrast were compared across the original and repeated outputs of the processing stream for all subjects in the subsample.

To compare voxelwise values, the [FSLCC](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Fslutils) tool was used to compute spatial cross-correlation between each matching pair of quantified images on a voxelwise basis. This was computed for both subject-space and normalised images. To compare ROI-wise values, the `diff` tool was used to determine whether ROI-wise quantifications estimated by the `3dROIstats` routine were identical.

```
orig=/data/joy/BBL/studies/pnc/processedData/nback/nback_201607/
repl=/data/joy/BBL/studies/pnc/processedData/nback/nback_201704_replication_AGG/
for s in $subj
do
echo "${s} Voxelwise cross-correlation: 2-back > 0-back, subject space"
fslcc ${orig}/${s}/task/sigchange/*2back-0back.nii.gz ${repl}/${s}/task/sigchange/*2back-0back.nii.gz
echo "${s} Voxelwise cross-correlation: 2-back > 0-back, standard space"
fslcc ${orig}/${s}/norm/*2back-0backStd.nii.gz ${repl}/${s}/norm/*2back-0backStd.nii.gz
echo "${s} ROI-wise quantification: 2-back > 0-back"
diff ${orig}/${s}/roiquant/JLF/*2back-0back.1D ${repl}/${s}/roiquant/JLF/*2back-0back.1D
done
```