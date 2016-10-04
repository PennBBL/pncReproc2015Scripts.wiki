# T1 Regional Modality QA Process

Brief: Regional data derived from various pipelines (detailed [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Regional-Data)) went through various QA steps. These involved:

1. Tertiary rating by three raters
2. Flagging for based on standard deviation
3. Manual review of flagged images

Each of these steps is further expanded upon below

## Tertiary Rating 

Brief: Raw anatomical images were viewed by three independent raters from within the BBL, who were trained by [David Roalf](http://davidroalf.com/) and [Theodore Satterthwaite](http://www.satterthwaitelab.com/tds/). Images were flagged on a tertiary scale(0-2). A zero indicates a non useable image. A one indicates a image of decent quality. A two indicates a image of superior quality. Images were flagged based on apparent motion, bias field issues, and ringing. **ADD QAP VALIDATION PAPER LINK WHEN PUBLISHED HERE**  

Scripts: Manual QA was performed on monstrum, the script used to QA all of the n1601 can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/visual_mprage_check_afgr.sh) Each of the three raters output csv's was combined and discrepancies were identified using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/findDiscordance.R). 

Here are the resulting mean across raters n for each bin:

0:    11  
.33:  9  
.66:  30  
1:    49  
1.33: 56  
1.66: 166  
2:    1280

## Outlier flagging

Following similar logic to the [freesurfer qa](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-QA-Pipeline) deviant images were identified for the JLF, CT, CT Seg, and GMD pipelines based on ROI outliers and a laterality check. The script used to perform this action can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/monstrum/overallQAJLF.R). This script was run on monstrum by [Angel](https://github.com/angelgar). 

This script resulted in various flags, the break down of flagging can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/n1601QAT1/chead/n1601_anatomicalFlagStatus.csv)

The inputs to this script are the quantified modality values for the JLF parcellation find below how these values were created:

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

`/data/joy/BBL/studies/pnc/summaryData_n1601_20160823/t1/n1601_antsCtVol_jlfVol.csv`

#### Atropos 3 Class GMD Values:

Brief: GMD values were produced for the JLF atlas using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh). The values were then prepared and a final output csv was written using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/prepAtroposGMDJLFOutput.R).

Output: The n1601 GMD values can be found here on chead:

`/data/joy/BBL/studies/pnc/summaryData_n1601_20160823/t1/n1601_jlfGMD.csv`

#### ANTsCT Values

Breif: CT values were produced for the JLF atlas using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh). The values were then prepared and a final output csv was written using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/prepAntsCTJLFOutput.R).

Output: The n1601 CT values can be found here on chead:

`/data/joy/BBL/studies/pnc/summaryData_n1601_20160823/t1/n1601_jlfCt.csv`



JLF volumes were produced by 

## Manual Check of Outliers

To ensure that the outliers were not flagged for 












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