##Materials and methods
###Emotion Identification BOLD imaging data from the Philadelphia Neurodevelopmental Cohort

##Overview
BOLD imaging data were acquired during the emotion identification task for subjects aged between 8 and 21; this task was based on the Penn Emotion Identification task described [here](http://www.sciencedirect.com/science/article/pii/S0165027009006153). For the original application to imaging data including task design, please cite [this paper](http://www.sciencedirect.com/science/article/pii/S0006899307026534). One prior PNC report has used this data--[Wolf et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4581844/) Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

The processing output directory for this pipeline is

`/data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610/`

##Acquisition
Acquisition is described on this paper: [(Satterthwaite et al., 2014)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3947233/)

##Processing
Emotional Identification task data was processed using the XCP Engine, a multi-modal toolkit for processing of neuroimages that deploys processing instruments from frequently used software libraries, including FSL, ANTs, and AFNI. The processing design specifications are freely and publicly available online as an [XCP design file (.dsn)](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingIdemo/designFiles/idemo_201610.dsn).

The idemo processing pipeline was executed using the following XCP command:
`xcpEngine -d /data/joy/BBL/projects/pncReproc2015/idemo/goReprocessingIdemo/designFiles/idemo_201610.dsn -m c`

####Distortion correction

During echoplanar image acquisition, the magnetic field introduces artefactual distortions into the acquired image, resulting in artefactual compaction or expansion (warping) of certain image regions. These distortions can be problematic; for instance, they may reduce the quality of image registration. Using information in B0-weighted fieldmaps (acquired concurrently with the echoplanar sequence), it is possible to correct for these field-induced distortions and "unwarp" the acquired image. Preparation of fieldmaps is described [elsewhere](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps).

The XCP Engine's distortion-correction (`dico`) module is currently designed for internal (BBL) use only. It deploys an internal [BBL-only script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh), which itself enwraps FSL's [FUGUE](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE) utility. During the distortion correction procedure, an approximation of the temporal signal-to-noise ratio (tSNR) was computed using [3dTstat](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dTstat.html) as the ratio of mean voxelwise intensity over time ("signal") to the standard deviation of (detrended) voxelwise intensity over time ("noise").
####Preprocessing and task modelling

Standard fMRI pre-processing steps were completed using FSL's [FEAT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT), which was deployed by the XCP Engine's `task` module. First, to allow time for equilibration of the magnetic field, the initial 6 volumes of the task-free scan were discarded and omitted from further processing, resulting in a 225-volume timeseries. Retrospective rigid realignment of all functional volumes to a selected reference was performed using [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) (Jenkinson et al., 2002). Brain voxels were identified and extracted using [BET](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BET) (Jenkinson et al., 2005). A temporal filter was applied with a high-pass cutoff of 0.01Hz. Next, images were spatially filtered in [SUSAN](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/SUSAN) using a Gaussian kernel of FWHM 6mm ([Smith and Brady, 1997](http://link.springer.com/article/10.1023/A:1007963824710)).

At this stage, in order to ensure subjects that displayed inordinately high levels of motion (for which retrospective regression approaches may not be as effective) did not bias outcomes of further analyses, high-motion subjects were flagged for exclusion on the basis of two measures. First, subjects were excluded from the sample because they exhibited an average framewise motion in excess of 0.50mm according to the mean relative RMS metric computed by MCFLIRT. Second, additional subjects were flagged for exclusion on the basis of maximal framewise movement in excess of 6mm (relative RMS metric, MCFLIRT).

The effects of task stimuli on the BOLD signal were computed using a general linear model as implemented in [FILM](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT/UserGuide#FILM_General_Linear_Model) with correction for local spatial autocorrelations. Thus, estimates of the contributions of each task stimulus were obtained as parameter (beta) weights. Also included as covariates in the linear model were 24 estimates of subject motion obtained from the MCFLIRT procedure. Next, contrasts of these estimates (CoPEs) were obtained, as were estimates of the error in these estimates (varCoPEs). The estimated contrasts were then converted to percent changes in the BOLD signal to enable comparison across subjects.

Contrasts obtained were as follows:
* CoPE1 : Task
* CoPE2 : AllEmo
* CoPE3 : Happy
* CoPE4 : Sad
* CoPE5 : Angry
* CoPE6 : Fear
* CoPE7 : Neutral
* CoPE8 : Happy > Neutral
* CoPE9 : Sad > Neutral
* CoPE10 : Angry > Neutral
* CoPE11 : Fear > Neutral
* CoPE12 : Threat (Angry + Fear)
* CoPE13 : Non-Threat (Happy + Sad)
* CoPE14 : Threat > NonThreat
* CoPE15 : Threat > Happy

The [task design file (.fsf)](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingIdemo/designFiles/idemo.fsf) is located here:
`/data/joy/BBL/projects/pncReproc2015/idemo/goReprocessingIdemo/designFiles/idemo.fsf`

####Coregistration
In order to enable ROI-based analyses and voxelwise standardisation across subjects, each subject's echoplanar image was registered first to the same subject's structural image and afterward to a common template space. This procedure entailed two sets of transforms: (1) a map between echoplanar and structural space, and (2) a map between structural and template space. The preparation of map (2) was handled by the [ANTs Cortical Thickness](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)) routine and is discussed elsewhere. Map (1) was generated by the XCP Engine's `coreg` module using the [boundary-based registration (BBR)](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FLIRT_BBR) metric in FLIRT ([Greve and Fischl, 2009](https://www.ncbi.nlm.nih.gov/pubmed/19573611)).

####Region of interest (ROI) analysis

Voxelwise signal change metrics were complemented using region of interest-based (ROI-wise) quantification of the voxelwise measures. Regions of interest were selected from a number of parcellations:

* [OASIS challenge labels](https://masi.vuse.vanderbilt.edu/workshop2012/index.php/Challenge_Labels) (generated for structural images using [joint-label fusion, JLF](https://www.ncbi.nlm.nih.gov/pubmed/22732662))
* Multimodal HCP ([Glasser et al., 2016](https://www.ncbi.nlm.nih.gov/pubmed/27437579))
* Task-free homogeneity ([Gordon et al., 2015](https://www.ncbi.nlm.nih.gov/pubmed/25316338))

For each parcellation, the mean estimates of signal change were computed in each parcel. ROI-wise quantification of image derivatives was computed using the XCP Engine's `roiquant` module. All quantification was completed in the subject's functional space; the `roiquant` module deployed ANTs transformation scripts to move structural-space parcellations (such as JLF-derived labels) and template-space parcellations (such as the multimodal Glasser parcellation) into functional space. As part of the quantification procedure, a check was performed to ensure that at least 50 percent of each (functional-space) region of interest contained brain tissue; regions of interest that failed to meet this criterion were assigned NA values for all signal change measures. This coercion to NA was applied for a total 2 subjects.

At last all the roi values were created together using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingIdemo/scripts/generateIdemoROIValues.R)

####Normalisation

Both the primary image and all derivatives were normalised to a common [template](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation) space, generated from a representative cohort of PNC subjects. The XCP Engine's `norm` module deploys ANTs-based diffeomorphic transforms to warp the subject's BOLD image into the conformation of the template, resulting in alignment of major neuroanatomical features across subjects. Following normalisation, additional subjects were flagged for exclusion on the basis of aberrant activation patterns.

####Voxelwise coverage assessment

Following the normalisation procedure, the quality of normalisation was assessed for all standardised brains using a voxelwise coverage metric. In brief, a number of _a priori_ control points were first specified in a manually generated mask. Control points were selected on the basis of their location near low-signal regions. Subsequently, the fraction of all control points included in each subject's normalised mask was computed. If any subject's normalised mask did not include all of the control points, then that subject was flagged for exclusion from a reduced voxelwise version of the imaging sample.

#Longitudinal Processing

##Overview
BOLD imaging data were acquired during the emotion identification task for subjects aged between 8 and 21; this task was based on the Penn Emotion Identification task described [here](http://www.sciencedirect.com/science/article/pii/S0165027009006153). For the original application to imaging data including task design, please cite [this paper](http://www.sciencedirect.com/science/article/pii/S0006899307026534). One prior PNC report has used this data--[Wolf et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4581844/) Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

The processing output directory for this pipeline is

`/data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610/`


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

were created together using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416_idemo815_generateROIvals.R)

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
