# T1 Regional Modality QA Process

Brief: Regional data derived from various pipelines (detailed [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs)) went through various QA steps. These involved:

1. Manual, independent rating of raw images in triplicate
2. Distribution-based flagging of quantified measures from pipeline output
3. Manual review of flagged images from #2

Each of these steps is further expanded upon below.

## Manual rating of raw T1 images

Raw anatomical images were viewed by three independent raters from within the BBL. Image quality was rated on a 0-2 scale, where 0 indicates an unusable image, 1 indicates a usable image with some visible artifact, and 2 indicates an image with minimal or no artifact.  

Scripts: Manual QA was performed on monstrum using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/visual_mprage_check_afgr.sh) 

Each of the three raters output csv's was combined and discrepancies were identified using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/findDiscordance.R). 

<span style="color:blue">*What kind of discrepancies? Between raters? What constitutes a discrepancy? Were any discrepancies identified?*</span>

The resulting mean across raters n for each bin are as follows:

<span style="color:blue">*The language above is unconventional*</span>

```
   0: 11  
 .33: 9  
 .66: 30  
   1: 49  
1.33: 56  
1.66: 166  
   2: 1280
```

**Note that any image that received one or more "0" rating was assigned a manual rating of 0 and considered unusable.**

<span style="color:blue">*Does this mean that the 0, .33, and .66 ratings were all combined into a single unusuable bin? Were there any images from other bins that were also assigned a manual rating of 'unusable'?*</span>

Images with rating >0 were considered usable, and the "average rating" across the three raters can be used as an indicator of image quality and a useful covariate for group-level analyses.


## Regional JLF ROI value production

Following similar logic to the [freesurfer qa](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-QA-Pipeline) images of potentially poor quality were identified based on outlying values from the quantified regional summary measures.  This was done for Volume, CT, CT Seg Volumes, and GMD pipelines.  Regional measures were flagged based on both raw regional values and laterality. The script used to perform this action can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/overallQAJLF.R). 

<span style="color:blue">*What are CT seg volumes? What is meant by laterality -- asymmetry or something else?*</span>

Note that this script was run on monstrum by [Angel](https://github.com/angelgar). 


This script resulted in various flags, the break down of flagging can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/chead/n1601_anatomicalFlagStatus.csv)

The inputs to this script are the quantified modality values for the JLF parcellation find below how these values were created:

<span style="color:blue">*The article should flow logically: it might make more sense not to wait to describe production of the inputs*</span>

#### JLF Volumes:

Brief: Volumes for all regions of the JLF segmentation were produced using [fslstats's](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Fslutils) histogram option. For instance, to produce regional volumes for 207 regions of interest corresponding to labels 0 through 2017, fslstats can be called as follows:

`fslstats <yourJlfLabels.nii.gz> -H 208 0 207`

Scripts: The final output for the JLF volume values were produced by scripts which can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/volumeValuesScripts). Find a brief explanation of these scripts and what they do below:

1. [prepareDataValues.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepareDataValues.sh): This is the top level script which should be called to produce all of the output. It can be called by:

`/bin/bash prepareDataValues.sh`

2. [prepSubjFields.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepSubjFields.R): This script is called from within prepareDataValues.sh and creates the proper bblid and scanid fields.

3. [prepVolHeader.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepVolHeader.R): This script is called within prepareDataValues.sh and creates the JLF column names.

4. [prepCtHeader.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepCtHeader.R): This script is called within prepareDataValues.sh and creates the ANTsCT segmentation column names.

5. [combineAllVolVals.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/combineAllVolVals.R): This script is called within prepareDataValues.sh and combines the QA variables and writes the proper output.

Output:  

`/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1601_jlfAntsCTIntersectionVol_20170412.csv`

#### Atropos 3 Class GMD Values:

Brief: GMD values were produced for the JLF atlas using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/postProc/antsCTPostProcAndGMD.sh). The values were then prepared and a final output csv was written using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/prepareValues/prepAtroposGMDJLF3classOutput.R).

Output: The n1601 GMD values can be found here on chead:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1601_jlfAtroposIntersectionGMD_20170410.csv `

#### ANTsCT Values

Brief: CT values were produced for the JLF atlas using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/postProc/antsCTPostProcAndGMD.sh). The values were then prepared and a final output csv was written using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/prepareValues/prepAntsCTJLFOutput.R).

Output: The n1601 CT values can be found here on chead:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1601_jlfAntsCTIntersectionCT_20170331.csv`

#### Outlier Identification  
Brief: Outliers were identified for each ROI for the aforementioned modalities. Outliers were termed to be anything greater or less then 2.5 standard deviations from the mean ROI value. Also performed were laterality checks to see if any subject's had deviations greater then 2.5 the mean lateral contrast. This was all performed in [this](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/overallQAJLF.R) script

## Manual Check of Outliers

Brief: To ensure that the outliers were flagged for data acquisition quality issues and not processing issues the images that were flagged for being outliers were viewed manually by [Angel Garcia de la Garza](https://github.com/angelgar) and [Adon Rosen](https://github.com/adrose). Based on the flagging outcomes produced by the aforementioned [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/overallQAJLF.R). The modality that was flagged as well as the brain extracted T1 from the output of the ANTsCT pipeline were viewed. The breakdown for the each individual subject's flagging status can be found on chead here:

`/data/joy/BBL/projects/pncReproc2015/n1601QAT1/flaggingBasedonSD/n1601_go_QAFlags_Structural_final.csv`

Scripts: 

[visualInspection.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/chead/visualInspection.sh): This script facilitated the visual inspection process.  
[prepFinalIncludeList.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/chead/prepFinalIncludeList.R): This script prepares the final include list based on the initial tertiary manual inspection and the outlier manual inspection

Output: Manual outlier inspection output csv's can be found her on chead:

Angel: `/data/joy/BBL/projects/pncReproc2015/n1601QAT1/manualQAOutput/agarzaoutfile16_08_18_15_52_00.csv`   
Adon: `/data/joy/BBL/projects/pncReproc2015/n1601QAT1/manualQAOutput/arosenoutfile16_08_18_13_23_16.csv`  

The final n1601 inclusion list can be found here on chead:

`/data/joy/BBL/studies/pnc/summaryData_n1601_20160823/t1/n1601_t1QaData.csv`

The final results of these QA steps were:

Include: 1531  
Exclude: 61    

##Mask creation for analysis of ANTsCT images 

For several projects, a mask of ANTsCT images is useful.  Unlike other modalities, which rely solely on coverage, per @cookpa, @antoniak created the mask based on the distribution of CT values.  Using a sample of n=1360 images (which pass T1 QA from the 1601 sample and health exclusion), we removed voxels where over half of the participants had a CT value of <0.1.  This procedure avoids floor effects where some voxels have many CT values of nearly zero.   The mask output is here:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/t1/n1601_antsCt_mask.nii.gz`

# Longitudinal QA Process
Brief: Similar procedures were taken to QA the longitudinal data. These included:  

1. Manual, independent rating of raw images in triplicate   
2. Distribution-based flagging of quantified measures from pipeline output  
3. Manual review of flagged images from #2  


## Raw image QA

Brief: Images were viewed using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n2416QAT1/chead/visual_mprage_check.sh) which was run on chead, separate to the raw image QA that was run on monstrum. The output rankings were combined using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n2416QAT1/chead/prepManualRanksCSV.R). The results of the triplicate rating can be found below:  

0:    16  
.33:  13  
.66:  37  
1:    81  
1.33: 132  
1.66: 286  
2:    1851

Output: `/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/t1struct/n2416_t1QaData_20170306.csv`

## Distribution-based flagging

Brief: The same outlier metrics calculated for the n1601 were applied to the n2416 longitudinal sample. This yielded a total of 167 from the longitudinal cohort being identified for further inspection. 61 images were flagged for antsCT segmentation volume outlier values, 57 for antsCT cortical thickness outlier values, 21 were flagged for GMD outlier values, and 34 were flagged for outlying JLF values. 

## Manual review of flagged images  

Brief: All images that were identified for having outlying values were then manually viewed by [Adon Rosen](https://github.com/adrose) and [Angel Garcia de la Garza](https://github.com/angelgar) to identify any processing issues. This was aided by [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n2416QAT1/chead/visualInspection.sh). The output from this script can be found on chead here:  
`/data/joy/BBL/projects/pncReproc2015/n2416QAT1/flaggingBasedonSD/` . 

The final n2416 QA csv can be found here:  
`/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/t1struct/n2416_t1QaData_20170306.csv`  

The final results of these QA steps were:

Include: 2339  
Exclude: 77   