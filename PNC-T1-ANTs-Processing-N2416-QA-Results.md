# T1 Regional Modality QA Process

Brief: Regional data derived from various pipelines (detailed [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Regional-Data)) went through various QA steps. These involved:

1. Manual, independent rating of raw images in triplicate
2. Distribution-based flagging of quantified measures from pipeline output
3. Manual review of flagged images from #2

Each of these steps is further expanded upon below

## Manual rating of raw T1 images

Raw anatomical images were viewed by three independent raters from within the BBL. Images were flagged on a 0-2 scale, where zero indicates an unusable image, one indicate a usable image with some visible artifact, and two indicates an image with no or only minimal artifact.  

Scripts: Manual QA was performed on monstrum and chead, the scripts used to QA all of the n2416 can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/visual_mprage_check_afgr.sh) and [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n2416QAT1/chead/visual_mprage_check.sh)

Each of the three raters output csv's was combined and discrepancies were identified using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n2416QAT1/chead/prepManualRanksCSV.R). 

The resulting mean across raters n for each bin are as follows:

0:    16  
.33:  13  
.66:  37  
1:    81  
1.33: 132  
1.66: 286  
2:    1851

**Images with rating >0 were considered usable, and the "average rating" across the three raters can be used as an indicator of image quality and a useful covariate for group-level analyses.**


## Regional JLF ROI value production

Following similar logic to the [freesurfer qa](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-QA-Pipeline) images of potentially poor quality were identified based on outlying values from the quantified regional summary measures.  This was done for JLF, CT, CT Seg, and GMD pipelines.  Regional measures were flagged based on both raw regional values and laterality. The script used to perform this action can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/overallQAJLF.R). The inputs to this script are the quantified modality values for the JLF parcellation find below how these values were created:

#### JLF Volumes:

Brief: JLF volumes were produced using [fslstats's](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Fslutils) histogram option. An example for how to call fslstats to produce a histogram for a JLF parcellation can be found below:

`fslstats <yourJlfLabels.nii.gz> -H 208 0 207`

Scripts: The final output for the JLF volume values were produced by scripts which can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/volumeValuesScripts). Find a brief explanation of these scripts and what they do below:

1. [prepareDataValues.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepareDataValues.sh): This is the top level script which should be called to produce all of the output. It can be called by:

`/bin/bash prepareDataValues.sh`

2. [prepSubjFields.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepSubjFields.R): This script is called from within prepareDataValues.sh and creates the proper bblid and scanid fields.

3. [prepVolHeader.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepVolHeader.R): This script is called within prepareDataValues.sh and creates the JLF column names.

4. [prepCtHeader.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/prepCtHeader.R): This script is called within prepareDataValues.sh and creates the ANTsCT segmentation column names.

5. [combineAllVolVals.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/volumeValuesScripts/combineAllVolVals.R): This script is called within prepareDataValues.sh and combines the QA variables and writes the proper output.

Output: The properly formatted volume values for the n1601 can be found here on chead:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1601_jlfAntsCTIntersectionVol_20170323.csv`

#### Atropos 3 Class GMD Values:

Brief: GMD values were produced for the JLF atlas using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh). The values were then prepared and a final output csv was written using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/prepareValues/prepAtroposGMDJLF3classOutput.R).

Output: The n2416 GMD values can be found here on chead:

`/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/t1struct/n2416_jlfAtroposIntersectionGMD_20170410.csv`

#### ANTsCT Values

Breif: CT values were produced for the JLF atlas using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh). The values were then prepared and a final output csv was written using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/prepareValues/prepAntsCTJLFOutput.R).

Output: The n2416 CT values can be found here on chead:

`/data/joy/BBL/studies/pnc/summaryData_n1601_20160823/t1/n1601_jlfCt.csv`

## Outlier flagging

Brief: Outliers were flagged using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/overallQAJLF.R). That script was written for the n1601 but the same procedure was performed for the n2416. 

## Manual Check of Outliers

Brief: To ensure that the outliers were flagged for data acquisition quality issues and not processing issues the images that were flagged for being outliers were viewed manually by [Angel Garcia de la Garza](https://github.com/angelgar) and [Adon Rosen](https://github.com/adrose). Based on the flagging outcomes produced by [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/overallQAJLF.R) The modality that was flagged as well as the brain extracted T1 from the output of the ANTsCT pipeline were viewed.  

Scripts: 

[visualInspection.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/chead/visualInspection.sh): This script facilitated the visual inspection process.  
[prepFinalIncludeList.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/chead/prepFinalIncludeList.R): This script prepares the final include list based on the initial tertiary manual inspection and the outlier manual inspection

Output: Manual outlier inspection output csv's can be found her on chead:

Angel: `/data/joy/BBL/projects/pncReproc2015/n2416QAT1/manualQAOutput/agarzaoutfile16_12_13_14_40_15.csv`   
Adon: `/data/joy/BBL/projects/pncReproc2015/n2416QAT1/manualQAOutput/arosenoutfile16_12_13_14_40_01.csv`  

The final n1601 inclusion list can be found here on chead:

`/data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/t1struct/n2416_t1QaData_20170306.csv`

The final results of these QA steps were:

Include: 2339  
Exclude: 77  
  

##Mask creation for analysis of ANTsCT images 

For several projects, a mask of ANTsCT images is useful.  Unlike other modalities, which rely solely on coverage, per @cookpa, @antoniak created the mask based on the distribution of CT values.  Using a sample of n=1360 images (which pass T1 QA from the 1601 sample and health exclusion), we removed voxels where over half of the participants had a CT value of <0.1.  This procedure avoids floor effects where some voxels have many CT values of nearly zero.   The mask output is here:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/t1/n1601_antsCt_mask.nii.gz`