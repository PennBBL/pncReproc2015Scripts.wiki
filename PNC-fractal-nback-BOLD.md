##Materials and methods
###Fractal n-back BOLD imaging data from the Philadelphia Neurodevelopmental Cohort

##Overview

Fractal n-back BOLD imaging data were acquired for a total 1461 subjects aged between 8 and 21 ([Satterthwaite et al., 2014](https://www.ncbi.nlm.nih.gov/pubmed/23921101), [2016](https://www.ncbi.nlm.nih.gov/pubmed/25840117)). Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

The final outputs of regional quantification and quality assessment are tabulated below:
```
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/nback/n1601_jlfNbackValues.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/nback/n1601_glasserNbackValues.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/nback/nbackQADataDictionary.csv
```

##Acquisition

Task-based imaging data were acquired on a Siemens Tim Trio 3T scanner with a 32-channel head receive coil. For each subject, approximately 11 1/2 minutes of functional data were acquired as BOLD-weighted timeseries (231 volumes; T<sub>R</sub> = 3000ms; T<sub>E</sub> = 32ms; FoV = 192 × 192mm; resolution 3mm isotropic). During the scan epoch, subjects were presented with 60s blocks of fractal stimuli in three task conditions, alternating with three 24s periods of rest. During rest, subjects were instructed to keep their eyes open and fixate on a white crosshair against a dark background. Additionally, each block of stimuli was preceded by a 9s period during which instructions for the upcoming block were displayed.

Performance of the fractal n-back task ([Ragland et al., 2002](http://www.ncbi.nlm.nih.gov/pubmed/12146684)) reliably activates the executive system; furthermore, the fractal version of this task can probe the developmental trajectory of working memory without the confound of lexical processing ([Schlaggar et al., 2002](http://www.ncbi.nlm.nih.gov/pubmed/12029136); [Brown et al., 2005](http://www.ncbi.nlm.nih.gov/pubmed/15297366)). Each task condition included a series of 60 fractal stimuli separated over three 20-stimulus blocks. Each stimulus was presented for 500ms with interstimulus intervals of 2500ms (60s per block). The three task conditions, ordered according to increasing working memory load, were the _0-back_, _1-back_, and _2-back_ conditions. During the _0-back_ condition, subjects were instructed to press a button in response to a single target stimulus. During the _1-back_ condition, subjects were instructed to press a button if the current stimulus matched the previous stimulus. During the _2-back_ condition, subjects were instructed to press a button if the current stimulus matched the stimulus presented two trials prior. The overall ratio of target stimuli to foil stimuli was maintained over all conditions as 1:3, with a total 15 target stimuli and 45 foil stimuli in each condition. Prior to the scan session, a mock scanning session was conducted to acclimate subjects to the scan environment.

A number of subjects were flagged for exclusion from the final sample as a result of either poor or incomplete task performance. These exclusion criteria are not yet detailed, but they will be in the future. INSERT LINK HERE WHEN THEY ARE.

##Processing

Fractal n-back data were processed using the XCP Engine, a multi-modal toolkit for processing of neuroimages that deploys processing instruments from frequently used software libraries, including FSL, ANTs, and AFNI. The processing design specifications are freely and publicly available online as an [XCP design file (.dsn)](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/nback_201607.dsn).

The n-back processing pipeline was executed using the following XCP command:

`xcpEngine -d /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/nback_201607.dsn -m c`

The software environment for data processing is also presented here for reference:

```
▤▥ ▤▤▥▤▤ ▤▥ DEPENDENCY/ENVIRONMENT CHECK RESULTS ▥▤ ▤▤▥▤▤ ▥▤
▥▤ ▤▤▥▤▤ ▥▤                                      ▤▥ ▤▤▥▤▤ ▤▥

ANALYSIS: nback_201605
 * Version AFNI_2011_12_21_1014
 * Version ANTs 34df7
 * Version FSL 5.0.8
 * Version ITK snap-3.4.0-beta
 * R version 3.2.3 (2015-12-10) -- "Wooden Christmas-Tree"
 * R scripting front-end version 3.2.3 (2015-12-10)
 ** ANTsR version      1.0 
 ** igraph version     1.0.1 
 ** optparse version   1.3.2 
 ** pracma version     1.9.3 
 ** signal version     0.7.6 
 * Version XCP Engine xcpEngine-v0.5.0-localrelease
 * FSLDIR=/share/apps/fsl/5.0.8
 * ANTSPATH=/data/joy/BBL/applications/ants_20151007/bin/
 * XCPEDIR=/data/joy/BBL/applications/xcpEngine
...Checking module-specific dependencies...
```

Finally, the cohort file can be located here:
`/data/joy/BBL/projects/pncReproc2015/nback/cohort_nback.csv`

####Distortion correction

During echoplanar image acquisition, the magnetic field introduces artefactual distortions into the acquired image, resulting in artefactual compaction or expansion (warping) of certain image regions. These distortions can be problematic; for instance, they may reduce the quality of image registration. Using information in B0-weighted fieldmaps (acquired concurrently with the echoplanar sequence), it is possible to correct for these field-induced distortions and "unwarp" the acquired image. Preparation of fieldmaps is described [elsewhere](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps).

The XCP Engine's distortion-correction (`dico`) module is currently designed for internal (BBL) use only. It deploys an internal [BBL-only script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh), which itself enwraps FSL's [FUGUE](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE) utility. During the distortion correction procedure, an approximation of the temporal signal-to-noise ratio (tSNR) was computed using [3dTstat](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dTstat.html) as the ratio of mean voxelwise intensity over time ("signal") to the standard deviation of (detrended) voxelwise intensity over time ("noise").

####Preprocessing and task modelling

Standard fMRI pre-processing steps were completed using FSL's [FEAT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT), which was deployed by the XCP Engine's `task` module. First, to allow time for equilibration of the magnetic field, the initial 6 volumes of the task-free scan were discarded and omitted from further processing, resulting in a 225-volume timeseries. Retrospective rigid realignment of all functional volumes to a selected reference was performed using [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) (Jenkinson et al., 2002). Brain voxels were identified and extracted using [BET](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BET) (Jenkinson et al., 2005). A temporal filter was applied with a high-pass cutoff of 0.01Hz. Next, images were spatially filtered in [SUSAN](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/SUSAN) using a Gaussian kernel of FWHM 6mm ([Smith and Brady, 1997](http://link.springer.com/article/10.1023/A:1007963824710)).

At this stage, in order to ensure subjects that displayed inordinately high levels of motion (for which retrospective regression approaches may not be as effective) did not bias outcomes of further analyses, high-motion subjects were flagged for exclusion on the basis of two measures. First, 69 subjects were excluded from the sample because they exhibited an average framewise motion in excess of 0.50mm according to the mean relative RMS metric computed by MCFLIRT. Second, a further 21 subjects were flagged for exclusion on the basis of maximal framewise movement in excess of 6mm (relative RMS metric, MCFLIRT).

The effects of task stimuli on the BOLD signal were computed using a general linear model as implemented in [FILM](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT/UserGuide#FILM_General_Linear_Model) with correction for local spatial autocorrelations. Thus, estimates of the contributions of each task stimulus were obtained as parameter (beta) weights. Also included as covariates in the linear model were 24 estimates of subject motion obtained from the MCFLIRT procedure. Next, contrasts of these estimates (CoPEs) were obtained, as were estimates of the error in these estimates (varCoPEs). The estimated contrasts were then converted to percent changes in the BOLD signal to enable comparison across subjects.

Contrasts obtained were as follows:
* CoPE1 : 0-back
* CoPE2 : 1-back
* CoPE3 : 2-back
* CoPE4 : 2-back > 0-back
* CoPE5 : 2-back > 1-back
* CoPE6 : 1-back > 0-back
* CoPE7 : Task (0-back, 1-back, and 2-back)

The [task design file (.fsf)](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/nback.fsf) is located here:
`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/nback.fsf`

####Coregistration

In order to enable ROI-based analyses and voxelwise standardisation across subjects, each subject's echoplanar image was registered first to the same subject's structural image and afterward to a common template space. This procedure entailed two sets of transforms: (1) a map between echoplanar and structural space, and (2) a map between structural and template space. The preparation of map (2) was handled by the [ANTs Cortical Thickness](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)) routine and is discussed elsewhere. Map (1) was generated by the XCP Engine's `coreg` module using the [boundary-based registration (BBR)](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FLIRT_BBR) metric in FLIRT ([Greve and Fischl, 2009](https://www.ncbi.nlm.nih.gov/pubmed/19573611)).

####Region of interest (ROI) analysis

Voxelwise signal change metrics were complemented using region of interest-based (ROI-wise) quantification of the voxelwise measures. Regions of interest were selected from a number of parcellations:

* [OASIS challenge labels](https://masi.vuse.vanderbilt.edu/workshop2012/index.php/Challenge_Labels) (generated for structural images using [joint-label fusion, JLF](https://www.ncbi.nlm.nih.gov/pubmed/22732662))
* Multimodal HCP ([Glasser et al., 2016](https://www.ncbi.nlm.nih.gov/pubmed/27437579))
* Task-free homogeneity ([Gordon et al., 2015](https://www.ncbi.nlm.nih.gov/pubmed/25316338))
* Lausanne atlas at scale 125 ([Cammoun et al., 2012](https://www.ncbi.nlm.nih.gov/pubmed/22001222))

For each parcellation, the mean estimates of signal change were computed in each parcel. ROI-wise quantification of image derivatives was computed using the XCP Engine's `roiquant` module. All quantification was completed in the subject's functional space; the `roiquant` module deployed ANTs transformation scripts to move structural-space parcellations (such as JLF-derived labels) and template-space parcellations (such as the multimodal Glasser parcellation) into functional space. As part of the quantification procedure, a check was performed to ensure that at least 50 percent of each (functional-space) region of interest contained brain tissue; regions of interest that failed to meet this criterion were assigned NA values for all signal change measures. This coercion to NA was applied for a total 2 subjects.

####Normalisation

Both the primary image and all derivatives were normalised to a common [template](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation) space, generated from a representative cohort of PNC subjects. The XCP Engine's `norm` module deploys ANTs-based diffeomorphic transforms to warp the subject's BOLD image into the conformation of the template, resulting in alignment of major neuroanatomical features across subjects. Following normalisation, a further n = 6 subjects were flagged for exclusion on the basis of aberrant activation patterns.

####Voxelwise coverage assessment

Following the normalisation procedure, the quality of normalisation was assessed for all standardised brains using a voxelwise coverage metric. In brief, a number of _a priori_ control points were first specified in a manually generated mask. Control points were selected on the basis of their location near low-signal regions. Subsequently, the fraction of all control points included in each subject's normalised mask was computed. If any subject's normalised mask did not include all of the control points, then that subject was flagged for exclusion from a reduced voxelwise version of the imaging sample. In addition to the 156 subjects excluded from the main n-back cohort, a further 46 subjects were identified for exclusion from voxelwise analyses in this manner. Thus, the final n-back sample included a total __1365__ subjects, while the final voxelwise n-back sample included a total __1319__ subjects.