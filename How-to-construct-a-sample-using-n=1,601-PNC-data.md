###note that the current paths are somewhat in flux as we update the data freeze; please talk w/ Ted or Kosha.  These are updated as of 1/9/17 but will change further.   

##Overview

The goal of this page is to provide a guide to how to construct a sample for an imaging project which uses the n=1,601 PNC dataset.  This wiki will be expanded over time, and no doubt will not cover all use cases.   However, it should be emphasized that historically in the PNC this has caused a good amount of confusion, created extra work, and indeed can harm reproducibility of results.  I have tried to outline this concisely here, but please follow up with questions (to Ted).

##Types of exclusion criteria

For all PNC imaging projects, there usually 2-4 general exclusion criteria that one needs to consider, each of which are based upon several data points.  

### 1) Subject level exclusion 

For each project, one should usually apply a subject level exclusion criteria, which removes participants with known medical conditions, etc.  Note, for some projects-- such as those focused on data quality, or medical co-morbidity, you may choose not to use one of these criteria.  However, the vast majority of projects will use one of  three common subject-level exclusion criteria described below:

a) _Low threshold normal, or “LTN”_.  This is used for _normative studies of brain development_, and stands for “low threshold for being considered normal.”  This criteria excludes participants for the following criteria that approximate many developmental studies which do not include detailed psychiatric assessments.  It should be emphasized that psychiatric assessment criteria are **NOT** considered in the LTN sample, as that would reduce the sample size by 60-70% due to the very high lifetime prevalence of conditions and the high sensitivity (but lower specificity) of clinical screening instruments used.  Thus, one should avoid calling the LTN participants "normal", "healthy", or "typically developing"-- many have a lifetime history of an anxiety disorder, mood disorder, or sub-threshold psychotic symptoms. For a truly squeaky clean ("typically developing") sample, one would need the "squeakyCleanExclude" label, below

Subjects only receive an LTN exclude if they have any of the following:

i) Current psychoactive medication use

ii) Medical problems that could impact brain function-- includes screening interview information, medical record review, and review of medications.

iii) A history of psychiatric hospitalization

iv) Incidentally-encountered abnormalities of brain structure that distorts brain anatomy and could impact registration, segmentation, etc-- determined by review of T1 image by a neuroradiologist, with follow-up review by TDS.  Note that small findings (pineal cyst, septum pellucidum) are not considered "distortionary" and do not lead to exclusion. 

b)  _Health exclude_.  This is used for clinical studies, and includes a wider set of subjects than LTN.  Thus, subjects are only excluded for:

i) Medical problems that could impact brain function. 

ii) Incidentally-encountered abnormalities of brain structure

Thus, note that "health exclude" allows for a broader set of subjects, and does not exclude those who are most psychiatrically ill and receiving treatment. 

c) _squeakyCleanExclude_ .   This category excludes all subjects with any screening diagnosis as found by the GOASSESS clinical screening instrument.  Note that this is NOT a commonly used criteria except for sensitivity analysis, and in general we would prefer to not have studies use this without a strong rationale; would discuss with your BBL liaison.

These criteria have been updated as of Jan 2017 and are now here:

/data/joy/BBL/studies/pnc/n1601_dataFreezeDec2016/health/n1601_health_20161214.csv

With column headers "healthExclude", "ltnExclude", and "squeakycleanExclude"

The data dictionary for this is here:

/data/joy/BBL/studies/pnc/n1601_dataFreezeDec2016/health//health_dictionary.txt


### 2) Structural imaging exclude ("t1Exclude") 

 For nearly all studies, participants with unusable T1 images should not be included in the analysis, as the T1 image is used for registration, etc.   (The only exception to this is diffusion studies where the DTITK registration is used that does not go through the T1 image.)  

The T1 QA process for the n=1601 is extensively documented [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-ANTs-Processing-N1601-QA-Results).  Freesurfer-specifc QA is also quite extensive, and described [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-QA-Pipeline.  

Note that we now (as of Jan 2017) have TWO different global T1 QA codes.  Both reflect manual QA of the raw T1 image. For everything EXCEPT freesurfer, use  `t1Exclude`. for Freesurfer, use `fsFinalExclude`.

All data is currently here:

/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/t1struct/n1601_t1QaData_v2.csv

And a data dictionary for that QA file is here:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/t1struct/t1QADataDictionary_v2.txt`


### 3) Modality-specific exclusions

The above subject level and structural exclusion criteria will remove participants with medical problems and an useable structural image, but does not consider data quality for each subsequent modality.  

For each modality, there is are a dedicated "processing" and "QA" wiki in this github repo (see [here for a list](https://github.com/PennBBL/pncReproc2015Scripts/wiki)), which describes the specific criterion used to make a data quality exclusion for that modality.  

In general, QA information for each modality is represented in the `n1601_[modality]QA.csv`, which should have an associated `[modality]QADataDictionary.txt`.

Most studies can can exclude participants based on the “[modality]Exclude" in that csv.  However, this depends somewhat on the resolution of the data being used for specific project.  Three common use cases are outlined below.

a)  _Regional data_.  For analyses of regional summary data (calculated via JLF parcellation, Glasser parcellation, etc), the standard “[modality]Exclude" can be used.   Parcels which lack coverage over <50% of the region are given an "NA".

b) _Voxelwise data._  For analyses of voxelwise data, an different code called  “[modality]ExcludeVoxelwise” should be used. This ensures coverage within the mask specified for each modality. The mask for each modality is located in the sequence folder.  

c) _Network data_  For analyses of networks, one can use the “[modality]Exclude" criterion, but **be aware** that you will need to evaluate coverage within your network of choice.  In the current XCP processing for BOLD timeseries, the mean timeseries value within the node is calculated without regard for whether the values are zero. 

**Note**: that networks which use the FS parcellation (i.e., laussane) should ideally apply an additional criterion for FS post-processing QA that evalutated the quality each reconstruction.  This process is detailed extensively [here.](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-QA-Pipeline). However at present all flagged recons are being manually evaluated-- look for this to be finalized by thanksgiving 2016.


### 4) Behavioral data exclusion

For analyses of the two task-based fMRI studies included in the PNC (fractal n-back task, emotion identification task), there is a final exclusion criteria based on behavioral performance.  The basic rationale is that if participants do not meet a basic, low level of task performance, their data is not valid.  

For the n-back task, this criterion is >6 non responses for the easy 0-back condition.  Because behavioral data is processed separately from the imaging data, this criterion is a separate spreadsheet:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/nback/n1601_nbackBehavior_from_20160207_dataRelease.csv`

The behavioral exclusion column is `nbackZerobackNrExclude`.

## Data quality covariates

While the above criterion will remove low-quality images, data quality can still impact group-level statistics and inference. Especially as data quality covaries with almost all subject-level effects of interest (age, psychopathology, cognition) it is suggested that a data quality covariate be used for all analyses.  The data quality covariate for each modality is in general rms motion over the course of the scan, and can be found in the `n1601_[modality]QA.csv`.  the only exception for this is analyses of t1 images, where the `averageRating` column should be used (see n1601 T1 QA wiki [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-ANTs-Processing-N1601-QA-Results) for more details).


## Summary

In general, most studies will need to apply each of the three criterion. In closing-- several general suggestions:

1) If you have questions, ask the collaborating BBL faculty on the project

2) Create dedicated code (ideally in R) that is well commented for sample selection, so that the way you arrive at your sample is clear and reproducible, and others can use it later for a project of similar design. 


## Contributions

_If you use this data for a poster or paper, please check with your BBL liaison re: author lists before distributing_

Danielle Bassett consulted regarding network analyses 

Graham Baum processed diffusion tractography data

Monica Calkins led the clinical assessment of the PNC

Rastko Ciric led pipeline development, and processed resting state data, ANTSCT data, and n-back data

Phil Cook consulted regarding ANTsCT pipeline, template construction, the JLF implementation of multi-atlas labelling, and probabalistic tractography

Christos Davatzikos consulted regarding RAVENS maps

Angel Garica de La Garza processed & QA'd RAVENS maps and emotion identification task

Raquel & Ruben Gur led the PNC

Tyler Moore developed all factor analyses for clincal and cognitive data

Megan Quarmley led FreeSurfer QA and processing

Chad Jackson provided systems management

David Roalf developed DTI pipeline, supervised DTI processing, and conducted DTI QA

Adon Rosen processed & QA'd regional structural measures, multi-atlas labels, B0 maps, all CBF/ASL data, and gray matter density maps

Kosha Ruparel lead data organization and management

Petra Rupert processed & QA'd scalar DTI data and probabilistic tractography data

Ted Satterthwaite supervised all image processing, QA, and documentation efforts



