##Overview
BOLD imaging data were acquired during the emotion identification task for subjects aged between 8 and 21; this task was based on the Penn Emotion Identification task described [here](http://www.sciencedirect.com/science/article/pii/S0165027009006153). For the original application to imaging data including task design, please cite [this paper](http://www.sciencedirect.com/science/article/pii/S0006899307026534). One prior PNC report has used this data--[Wolf et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4581844/) Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

The processing output directory for this pipeline is

`/data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610/`
Processing

### Processing
The longitudinal data was processed using the pipeline described here. [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Emotion-Identification-('idemo')-Task-fMRI-Data-Processing). We arrived to the final longitudinal sample (805 subjects) using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/checkIdemoRawData.sh). We used the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416Idemo_generateCohortFile_2016Dec15.sh) to generate the cohort file that was passed to the XCP Pipeline. This is the [design file](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416Idemo_DesignFile_2016dec15.dsn) that was used to process the data. 

####Region of interest (ROI) analysis

Voxelwise signal change metrics were complemented using region of interest-based (ROI-wise) quantification of the voxelwise measures. Regions of interest were selected from a number of parcellations:

* [OASIS challenge labels](https://masi.vuse.vanderbilt.edu/workshop2012/index.php/Challenge_Labels) (generated for structural images using [joint-label fusion, JLF](https://www.ncbi.nlm.nih.gov/pubmed/22732662))
* Multimodal HCP ([Glasser et al., 2016](https://www.ncbi.nlm.nih.gov/pubmed/27437579))
* Task-free homogeneity ([Gordon et al., 2015](https://www.ncbi.nlm.nih.gov/pubmed/25316338))

For each parcellation, the mean estimates of signal change were computed in each parcel. ROI-wise quantification of image derivatives was computed using the XCP Engine's `roiquant` module. All quantification was completed in the subject's functional space; the `roiquant` module deployed ANTs transformation scripts to move structural-space parcellations (such as JLF-derived labels) and template-space parcellations (such as the multimodal Glasser parcellation) into functional space. As part of the quantification procedure, a check was performed to ensure that at least 50 percent of each (functional-space) region of interest contained brain tissue; regions of interest that failed to meet this criterion were assigned NA values for all signal change measures. This coercion to NA was applied for a total 2 subjects.

At last all the roi values and QA values are located here:
`/data/joy/BBL/projects/pncReproc2015/idemo/goReprocessingLongitudinalVals/dataRelease`

were created together using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/IDEMO_2416/idemo/goReprocessingLongitudinalVals/processing/n2416_idemo815_generateROIvals.R)

###QA Process

The longitudinal data was QA'ed using the pipeline described here. [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Idemo-n=1,601-QA)

We flagged 97 subjects based on five categories:

* __A.__ idemo data not acquired (We acquired 805)
* __B.__ Voxelwise coverage (>0 inclusion points not covered)
* __C.__ Mean activation (+/- 2SD in an _a posteriori_ map of the executive network, combined with qualitative visual inspection)
* __D.__ Maximum relative RMS displacement (> 6 mm framewise)
* __E.__ Mean relative RMS displacement (> 0.5 mm framewise)

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/QA/n815_idemo_AssembleQA.R) used to do this. 

This is the path to the output QA: `/data/joy/BBL/projects/pncReproc2015/idemo/goReprocessingLongitudinalVals/dataRelease/n815_idemo_FinalQA.csv`

The data dictionary can be found here: `/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/idemo/n1601_idemo_FinalQA_Dictionary.txt`

More extensive documentation for each specific inclusion criterion can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Idemo-n=1,601-QA)

The table of exclusions follows. The left-hand column indicates the number of subjects flagged for each set of exclusion criteria.

```
n      FLAGS
-----------------
718   [No flags]
10    A
40     B
38      C
13     D
10     E
2      BD
2      BE
6     DE
1      BCD
2      BDE
4     CDE
1      BCDE
```
In summary, the total sample size was __n = 718__ with voxelwise exclusion applied and __n = 754__ without applying voxelwise exclusion (criterion __B__).
