(Repository current as of commit 84ddaf7)

# Selection of the final sample for resting BOLD data: metrics for assessment of image quality
As part of the processing procedure for resting BOLD imaging data, the quality of all acquired images was assessed according to a number of metrics. For each of five quality metrics, a minimal inclusion threshold was established. Subjects that failed to meet this threshold were omitted from the final sample.

The final tabulation of quality values and the dictionary are located here:
```
(CROSS-SECTIONAL)
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/rest/n1601_RestQAData.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/rest/restQADataDictionary.csv
(LONGITUDINAL)
/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/rest/n2416_RestQAData.csv
/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/rest/restQADataDictionary.csv
```
Reasons for exclusion/metrics of quality included (thresholds in parentheses):
* __A.__ resting data not acquired
* __B.__ Voxelwise coverage (>0 inclusion points not covered)
* __C.__ Number of frames with motion exceeding 0.25mm (> 20 frames)
* __D.__ Mean relative RMS displacement (> 0.2 mm framewise)

The tables of exclusions follow. The left-hand column indicates the number of subjects flagged for each set of exclusion criteria.

```
CROSS-SECTIONAL SAMPLE (n = 1601)
n      FLAGS
-----------------
1102   [No flags]
196    A
21     B
45     C
7      D
193    CD
29     BCD
```
In summary, the total cross-sectional sample size was __n = 1102__ with voxelwise exclusion applied and __n = 1123__ without applying voxelwise exclusion (criterion __B__).


```
LONGITUDINAL SAMPLE (n = 2416)
n      FLAGS
-----------------
1709   [No flags]
292    A
38     B
66     C
14     D
1      BC
254    CD
42     BCD
```
In summary, the total longitudinal sample size was __n = 1709__ with voxelwise exclusion applied and __n = 1747__ without applying voxelwise exclusion (criterion __B__).

Quality variables were aggregated by the [resting quality assessment script, located here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/restbold/quality/restQA2):
`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/restbold/quality/restQA2`

More extensive documentation for each specific inclusion criterion follows.

#### Voxelwise coverage

Voxelwise coverage was assessed on the basis of point-by-point exclusion. First, a number of _inclusion points_ were selected on the basis of their proximity to regions of poor coverage or signal dropout. Next, a mask containing these inclusion points was generated:

```
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/rest/n1601_RestCoverageMask.nii.gz (CROSS-SECTIONAL)
/data/joy/BBL/studies/pnc/n2416_dataFreeze2016/neuroimaging/rest/n2416_RestCoverageMask.nii.gz (LONGITUDINAL)
```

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

#### Regression testing

In order to ensure the replicability of resting processing outputs, a subsample of 20 subjects was selected at random from among the members of the resting cohort that were not flagged on the basis of image quality. Next, the full processing pipeline was repeated for these 20 subjects. Voxelwise and ROI-wise ReHo and ALFF values were compared across the original and repeated outputs of the processing stream for all subjects in the subsample.

To compare voxelwise values, the [FSLCC](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Fslutils) tool was used to compute spatial cross-correlation between each matching pair of quantified images on a voxelwise basis. This was computed for both subject-space and normalised images. To compare ROI-wise values, the `diff` tool was used to determine whether ROI-wise quantifications estimated by the `3dRdROIstats` routine were identical.

```
orig=/data/joy/BBL/studies/pnc/processedData/restbold/restbold_201607151621
repl=/data/joy/BBL/studies/pnc/processedData/restbold/restbold_replication
for s in $subj
do
echo "${s} Voxelwise cross-correlation: Regional homogeneity, subject space"
fslcc ${orig}/${s}/reho/*reho.nii.gz ${repl}/${s}/reho/*reho.nii.gz
echo "${s} Voxelwise cross-correlation: Amplitude of low-frequency fluctuations, subject space"
fslcc ${orig}/${s}/alff/*alff.nii.gz ${repl}/${s}/alff/*alff.nii.gz
echo "${s} ROI-wise quantification: Regional homogeneity"
diff ${orig}/${s}/reho/roi/JLF/*_JLF_val_reho.1D ${repl}/${s}/reho/roi/JLF/*_JLF_val_reho.1D
echo "${s} ROI-wise quantification: Amplitude of low-frequency fluctuations"
diff ${orig}/${s}/alff/roi/JLF/*_JLF_val_alff.1D ${repl}/${s}/alff/roi/JLF/*_JLF_val_alff.1D
done
```