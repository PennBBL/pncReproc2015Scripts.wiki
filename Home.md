Welcome to the set of wikis for PNC image processing and QA. At present, this is where all code for subject-level processing and QA of local PNC data lives.  As is obvious from the name of the repository, this process was last started several years ago (2015).  It is quite likely that the PNC will be comprehensively reprocessed using next-generation pipelines relatively soon (check with @sattertt).  At present, documentation for the PNC includes general wikis, processing wikis, and QA wikis. General wikis include information on [sample construction](https://github.com/PennBBL/pncReproc2015Scripts/wiki/How-to-construct-a-sample-using-n=1,601-PNC-data) and an overview of measures in the data freeze.  For each imaging modality, there are a minimum of two wikis: a _processing wiki_ and a _qa wiki_.   In certain cases where multiple processing pipelines have been run, like for T1-weighted structural imaging, there are multiple processing and QA wikis.   

On the CFN filesystem, the project directory for this is here:

`/data/jag/BBL/projects/pncReproc2015`

This github repo is cloned and operates from here:

`/data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts`




# General Wikis

### [Sample Construction](https://github.com/PennBBL/pncReproc2015Scripts/wiki/How-to-construct-a-sample-using-n=1,601-PNC-data)

This wiki details principles for deciding who should be in your sample for an analysis project.  This step is *critical* and impacts all subsequent results-- it is strongly recommended that this step is independently replicated (see the [project reproducibility guide](https://github.com/PennBBL/labHome/wiki/Project-Reproducibility-Guide). Being consistent with prior papers is important; it is always worth discussing this with your BBL faculty liaison for the project.

### Overview of the n=1,601 dataFreeze.

{coming soon}
 
# Data processing

## T1 Processing and QA

Several different T1 image processing pipelines were run as part of the PNC, which can be grossly divided into those that use ANTs (cortical thickness, regional segmentation with multi-atlas labeling), volumetric RAVENS maps that use DRAMMS, and Freesurfer.   There is fairly extensive documentation for all pipelines, as detailed below.  Furthermore, structural covariance networks constructed using non-negative matrix factorization are available for ANTs cortical thickness and RAVENS images.

### T1 processing using ANTs

PNC T1 QA Procedure - quality assurance procedure for the T1 PNC data.  Note that this QA applies to both ANTs and RAVENS, but Freesurfer has a relatively independent QA procedure.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-QA-Procedure

PNC T1 Processing with ANTs - deriving cortical thickness and gray matter density from PNC data.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs

PNC T1 Image segmentation with ANTs multi atlas labeling and joint label fusion.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Image-segmentation-with-multi-atlas-labeling


### Ravens

PNC RAVENS Pipeline QA - quality assurance pipeline for the RAVENS images.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-RAVENS-Pipeline-QA

RAVENS Pipeline - processing of Ravens data.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Ravens-Pipeline#ravens-pipeline


### NMF 

Structural covariance networks using NMF: for ANTsCT and RAVENS images.

* https://github.com/PennBBL/pncNMF/wiki/Deriving-NMF-Components-from-T1-PNC-Data

See also the NMF tutorial w/ an example data

* https://github.com/PennBBL/tutorials/wiki/NMF-tutorial

### Freesurfer  

FreeSurfer n2416 Processing and QA - process FreeSurfer v5.3 for all the n2416 dataset on CFN and subsequently to run FreeSurfer automatic QA pipeline, and perform FreeSurfer Manual QA Review on all flagged images.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-n2416-Processing-and-QA

FreeSurfer v5.3 CFN Automatic QA Pipeline Overview - automated quality assurance procedures for the FreeSurfer data.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Automatic-QA-Pipeline-Overview

FreeSurfer v5.3 CFN Manual QA Review n1601 - manual quality assurance procedures for the FreeSurfer data.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Manual-QA-Review-n1601

FreeSurfer v5.3 CFN Processing Pipeline Overview - processing steps for the FreeSurfer data.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline-Overview

FreeSurfer v5.3 CFN Longitudinal Processing Pipeline - GO1, GO2, and Go3 data were processed through FreeSurfer cross-sectional v5.3 then through the longitudinal pipeline.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Longitudinal-Processing-Pipeline


### Dico  

PNC distortion correction - how Dico'ed images for PNC ASL, iDemo, frac2back, and restbold were created.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico


### Diffusion  

PNC Quality Assurance for diffusion weighted imaging data.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Quality-Assurance-for-diffusion-weighted-imaging-data

DTI Mask Creation - describes the creation of a DTI coverage mask and the script used.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/DTI-Mask-Creation

PNC DTI - preprocessing of diffusion weighted imaging data in the PNC.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-DTI

PNC DTI Deterministic Tractography Pipeline (DSI Studio) - generate dilated gray matter parcellations in subject diffusion space, run deterministic tractography in DSI Studio, and generate structural connectivity matrices using the newly created parcellations and tractography output.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-DTI---Deterministic-Tractography-Pipeline-(DSI-Studio)


### ASL

PNC ASL QA - how PCASL data was quality checked.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL-QA

PNC ASL - how PCASL time series were quantified.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL


### Rest Bold

PNC resting BOLD sample and QA - sample selection and quality assessment for resting BOLD data.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-resting-BOLD:-sample-selection-and-quality-assessment

PNC resting BOLD pipeline - processing task-free/resting BOLD data from the Philadelphia Neurodevelopmental Cohort.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-resting-BOLD

### N-back task

PNC fractal nback BOLD sample and QA - sample selection and quality assessment for fractal n-back BOLD data.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-fractal-nback-BOLD:-sample-selection-and-quality-assessment

PNC fractal nback BOLD pipeline - processing of the Fractal n-back BOLD imaging data from the Philadelphia Neurodevelopmental Cohort.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-fractal-nback-BOLD


### Idemo  

PNC Idemo QA - quality assurance pipeline for the IDEMO protocol.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Idemo-QA

PNC Emotion Identification ('idemo') Task fMRI Data Processing - processing of BOLD imaging data for the emotion identification task.

* https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Emotion-Identification-('idemo')-Task-fMRI-Data-Processing

