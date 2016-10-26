##Overview

The goal of this page is to provide a guide to how to construct a sample for an imaging project which uses the n=1,601 PNC dataset.  This wiki will be expanded over time, and no doubt will not cover all use cases.   However, it should be emphasized that historically in the PNC this has caused a good amount of confusion, created extra work, and indeed can harm reproducibility of results.  

Two general suggestions include:  
1) if you have questions, ask the collaborating BBL faculty on the project
2) create dedicated code (ideally in R) that is well commented for sample selection, so that the way you arrive at your sample is clear and reproducible, and others can use it later for a project of similar design.  


##Types of exclusion criteria

For all PNC imaging projects, there usually 2-3 general exclusion criteria that one needs to consider, each of which are based upon several data points.  

1) **Subject level exclusion.**  For each project, one should usually apply a subject level exclusion criteria, which removes participants with known medical conditions, etc.  Note, for some projects-- such as those focused on data quality, or medical co-morbidity, you may choose not to use one of these criteria.  However, the vast majority of projects will use one of  two common subject-level exclusion criteria described below:

a) _Low threshold normal, or “LTN”_.  This is used for _normative studies of brain development_, and stands for “low threshold for being considered normal.”  This criteria excludes participants for the following criteria that approximate many developmental studies which do not include detailed psychiatric assessments.  It should be emphasized that psychiatric assessment criteria are **NOT** considered in the LTN sample, as that would reduce the sample size by 60-70% due to the very high lifetime prevalence of conditions and the high sensitivity (but lower specificity) of clinical screening instruments used.  Thus, one should avoid calling the LTN participants "normal", "healthy", or "typically developing"-- many have a lifetime history of an anxiety disorder, mood disorder, or sub-threshold psychotic symptoms. For a truly squeaky clean ("typically developing") sample, one would need the "TD" label from the clinical data, and is not recommended for most studies except as a sensitivity analysis.

Subjects only receive an LTN exclude if they have any of the following:

i) Current psychoactive medication use

ii) Medical problems that could impact brain function-- includes screening interview information, medical record review, and review of medications.

iii) A history of psychiatric hospitalization

iv) Incidentally-encountered abnormalities of brain structure that distorts brain anatomy and could impact registration, segmentation, etc-- determined by review of T1 image by a neuroradiologist, with follow-up review by TDS.  Note that small findings (pineal cyst, septum pellucidum) are not considered "distortionary" and do not lead to exclusion. 

b)  _Health exclude_.  This is used for clinical studies, and includes a wider set of subjects than LTN.  Thus, subjects are only excluded for:

i) Medical problems that could impact brain function. 

ii) Incidentally-encountered abnormalities of brain structure

Thus, note that "health exclude" allows for a broader set of subjects, and does not exclude those who are most psychiatrically ill and receiving treatment. 

These criteria are represented at present (10/26/2016) `health/healthexclude_ltn.csv` file with column headers "healthExclude" and "ltnExclude".


2) **Structural imaging exclude ("t1Exclude").**  For nearly all studies, participants with unusable T1 images should not be included in the analysis, as the T1 image is used for registration, etc.   (The only exception to this is diffusion studies where the DTITK registration is used that does not go through the T1 image.)  The T1 QA process for the n=1601 is extensively documented [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-ANTs-Processing-N1601-QA-Results).

In the data repository directory, this data is here:

`neuroimaging/t1struct/n1601_t1QaData.csv` 

And a data dictionary for that QA file is here:

`neuroimaging/t1struct/t1QADataDictionary.txt`


•	T1 exclusion.  For each project, one should also apply an exclusion for subjects who have a T1 scan with quality that is too low to use for registration, segmentation.  
o	This is in the “n1601_t1QaData.csv” sheet under “t1Exclude”
•	For each specific imaging modality in a project, one must apply the modality-specific QA exclusion code. 
o	NOTE: regardless of modality, one should eThe exception to this is the T1 scan, which has a global “t1Exclude” variable which applies to both regional and voxelwise analyses
o	For any voxelwise analyses of imaging data, one should additionally use “[modality]ExcludeVoxelwise” code. This ensures coverage within the mask specified for each modality.
