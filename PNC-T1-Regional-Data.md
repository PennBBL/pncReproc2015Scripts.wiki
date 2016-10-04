# How Anatomical Images were Processed 

General Overview: Various metrics can be derived from the anatomical T1 mprage image. These inculde, but are not limited to:  

1. [Cortical Thickness](http://noodle.med.yale.edu/papers/tmicortex.pdf) 
2. [ROI volume](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3837555/)  
3. [Gray Matter Density](https://www.ncbi.nlm.nih.gov/pubmed/9343609)

Each respective pipeline is expanded upon below.

## Cortical Thickness

Cortical thickness looks to find the respective voxel's distance from the white matter to the csf. The required input for this operation to occur is a raw structural mprage image.  

This task was performed using [ANTs'](https://github.com/stnava/ANTs) cortical thickness pipeline. The pipeline is detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/19150502). The major workhorse behind this pipeline is a bash script which is found within the ANTs release, [here](https://github.com/stnava/ANTs/blob/master/Scripts/antsCorticalThickness.sh) is a link to the script. The BBL implemented this script and called it using [this](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCT_sge.sh) bash script in order to run this on the PNC sample. 
  
A more detailed breakdown of the ANTsCT pipeline, specific to the BBL's implementation, can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)#pipeline)

Cortical thickness ROI values were produced using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh). It follows logic similar to that of the [roiqaunt](https://github.com/PennBBL/restBold/blob/master/modules/roiquant/roiquant.mod), in that [afni's](https://afni.nimh.nih.gov/afni/) [3dROIstats](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dROIstats.html) was used to produce the average value within each ROI for the specified mask. GMD values are also produced in this script and will be further expanded upon lower in this wiki. 

## Joint Label Fusion

Joint label fusion is a system to apply a ROI label to a anatomical image using a registration based segmentation method. The required input in order to run JLF following the BBL's steps are a brain extracted image from the output of the [ANTsCT pipeline](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT).

JLF Also required a specific ANTs build which can be found on chead here:

`/data/joy/BBL/applications/ANTsJLF_201603/`

The hierarchy of scripts required to call ants JLF is as follows 1 being the highest level script which is called:

1. [submitWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/submitWrapper.sh)  
2. [run_JLF_wrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/run_JLF_wrapper.sh)
3. [antsJLF_OASIS30CustomSubset_afgr.pl](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/antsJLF_OASIS30CustomSubset_afgr.pl)
4. [antsJointLabelFusion.sh](https://github.com/stnava/ANTs/blob/master/Scripts/antsJointLabelFusion.sh)

In order to submit JLF jobs in bulk to [CFN's](https://cfn.upenn.edu/index.htm) sge grid run the submitWrapper script as follows:

`submitWrapper.sh 1`

In order to run one subject specifically run the antsJLF_OASIS30CustomSubset_afgr.pl script as follows:

`antsJLF_OASIS30CustomSubset_afgr.pl <inputBrain.nii.gz> <outputFileRoot> <brainExtractedFlag> <keepWarpsFlag> <atlasSubset>`

The atlas subset used to process the PNC was the Younger24 subset of the [OASIS](http://www.oasis-brains.org/) label set. Here are the demographics of this atlas subset:

  Sex   
  F:16  
  M: 8   

 Age  
 Min.   :18.00  
 1st Qu.:20.00          
 Median :22.50  
 Mean   :24.96  
 3rd Qu.:28.25  
 Max.   :45.00  

The OASIS label set can be found here on chead:

`/data/joy/BBL/labelSets/OASIS30/`

## GMD

GMD values are actually the results from a soft segmentation of a structural image. The soft segmentation used to produce the GMD values came from [Atropos](https://www.ncbi.nlm.nih.gov/pubmed/21373993) tool which is part of the [ANTs'](https://github.com/stnava/ANTs/) toolkit.

The GMD processing is dependent upon the completion of the ANTsCT pipeline, following the completion of cortical thickness processing GMD and CT values were produced using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh)









a) manual QA of raw images.  All images were rated by three independent raters (KS, PV, JB), on a 0-2 scale

b) post-processing QA. Images received post-processing QA based on the output of three related pipelines: JLF, antsCT, and Atropos GMD. 

QA was conducted primarily at a regional level.

[Cortical Thickness] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) values     
[Cortial Thickness Segmentation] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) values  
[JLF Segmentation] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/procScripts) values  
[Gray Matter Density] (Link to Come) values  

[@arosen-- would describe what these are a bit here, link to papers to cite for the methods here]
[@arosen-- also would note explicitly here that the ANTsCT pipeline produces both a six-class segmentation with raw volumes (which was QA'd directly), as well as a cortical thickness image (which was QA'd regionally using JLF parcels).]

[@arosen-- would also link to the wikis for each of these pipelines-- i.e., need a brief wiki for ANTsCT, JLF, GMD. ideally a wrapper can be made to combine these moving forward for other studies . . . but document what you did for these first]

While we considered having separate QA output values for each pipeline, convergent results across pipelines lead us to assign a single outcome value across pipelines.N otably, quality of brain extraction is critical to all multi-modal imaging; this was a particular point of focus throughout.  

##Manual QA

[adon summarize steps here and scripts folks used, also have paths to output files]


##Post-process QA

[@arosen would be a bit more specific about input data, including paths to input files]

Following steps include flagging outliers from the various pipelines various steps went this, below are the steps involved.

[@arosen would break up the production of the regional files from the subsequent QA process-- separate header]
1. Produce JLF ROI quantified volumes - for each modality - across all subjects  [@arosen-- this is confusing for the 6 class segmentation from ANTs. . ]



2. Produce quality metrics across all subjects  [@arosen-- this is confusing. would define quality measures up front]
3. Collate CSV's from steps 1 and 2
4. Identify Outliers
5. Visually inspect associated flagged and raw anatomical images 

## JLF Volume

Scripts involved:

1. [Call script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepareDataValues.sh)
2. [Subject Field Fix Script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepSubjFields.R)
3. [Prep JLF Header Script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepVolHeader.R)
4. [Prep CT Header Script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepCtHeader.R)
5. [Prepare final CSV Script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/combineAllVolVals.R)  
6. [Outlier Flag Script](AFGR will add later)  [@arosen would add!]

Scripts Summary:  [@arosen-- confusing to have scripts and description separated.  requires going back and forth to figure out what "this script" is.  integrate above list and below description].

1. This script [@arosen-- which script?], which should be run on the CFN cluster, and is a wrapper for scripts 2-5, but it also creates a csv file with a voxel count for each intensity value within the JLF and ANTsCT segmentations. This is performed using fslmaths below is an example:  

    `fslstats <yourJLFSegmentationLabelImage.nii.gz> -H 208 0 207`  
2. This script is used to turn our image path into the proper bblid and datexscanid columns
3. This script is used to append the proper JLF volume column names to our voxel count files. The general format for column headers is _sequence__parcellation__metric__ROI_. Using this formula an example JLF column name would be mprage_jlf_vol_R_Thal. Scripts important to this file include:  [@arosen-- make these sub-points a different system-- confusing to have numbered list within a numbered list]
1.) /data/joy/BBL/projects/pncReproc2015/jlf/volumeValues/jlfVolNames.csv the output column names in a vector  
2.)/data/joy/BBL/projects/pncReproc2015/jlf/volumeValues/justMuseColNamesafgrEdits.csv all JLF segmentation value names and the associated intensity value - after AFGR made edits to names   
3.)/data/jet/grosspeople/Volumetric/SIEMENS/pipedream2014/antsMalf/data/OASIS30/labelLists/OASIS30Labels.csv all JLF segmentation value names and their associated intensity value   
4. Performs same task as 3 but with Cortical Thickness segmentation data
5. Combines the ANTsCT segmentation and JLF segmentation volume values
6. This script identifies outliers for each JLF volume value, an outlier is identified as anything >|< 2.5 std's of the mean. It also performs a laterality check. The laterality check is performed by taking the difference of the l and r hemisphere ROI's and then dividing this by the sum of the left and right ROI's. After those values are created a 2.5 std threshold is applied to the new distribution to find images with laterality differences. 

## ANTsCT

Scripts Involved:

1. [ANTsCT PostProc Script](Waiting on @egenn's paper to be published before making code public)
2. [ANTsCT Values Prep Script](Needs to be uploaded)  [

Scripts Summary:

1. This script is used to calculate GMD as well as ROI wise values. The GMD procedure was taken from [Stathis'](http://egenn.github.io/ssnn.html) GMD subject space pipeline. **ADD A LINK TO HIS PAPER WHEN AVAILABLE**

[@arosen-- need clear links to output files, description of output and a data dictionary to headers]