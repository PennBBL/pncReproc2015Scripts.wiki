# Mprage and Mprage Processed Image's QA Process

General Overview: T1 images were re-QA'ed in order to ensure that the processed T1 images were of a quality which would allow for accurate quantification of:

[Cortical Thickness] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) values     
[Cortial Thickness Segmentation] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) values  
[JLF Segmentation] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/procScripts) values  
[Gray Matter Density] (Link to Come) values  

Of course also to ensure that the brain extraction which is a sub routine of the [Cortical Thickness] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) pipeline was performed accurately. Another motivation was to also ensure that the images would be able to be accurately co registered to within the [xcpEngine](https://github.com/PennBBL/restBold). 

To perform this several steps were taken, the first and foremost important were 3 manual raters from within the BBL went through and rated each individual 1601 mprage on a 3 point scale, this will be further explored in AFGR's T1QA paper to be...(AFGR will add a link to said paper when available). 

Following steps include flagging outliers from the various pipelines various steps went this, below are the steps involved.

1. Produce JLF ROI quantified volumes - for each modality - across all subjects
2. Produce quality metrics across all subjects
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
6. [Outlier Flag Script](AFGR will add later)

Scripts Summary:

1. This script, which should be run on chead, and is a wrapper for scripts 2-5, but it also creates a csv file with a voxel count for each intensity value within the JLF and ANTsCT segmentations. This is performed using fslmaths below is an example:  

    `fslstats <yourJLFSegmentationLabelImage.nii.gz> -H 208 0 207`  
2. This script is used to turn our image path into the proper bblid and datexscanid columns
3. This script is used to append the proper JLF volume column names to our voxel count files. The general format for column headers is _sequence__parcellation__metric__ROI_. Using this formula an example JLF column name would be mprage_jlf_vol_R_Thal. Scripts important to this file include:  
1.) /data/joy/BBL/projects/pncReproc2015/jlf/volumeValues/jlfVolNames.csv the output column names in a vector  
2.)/data/joy/BBL/projects/pncReproc2015/jlf/volumeValues/justMuseColNamesafgrEdits.csv all JLF segmentation value names and the associated intensity value - after AFGR made edits to names   
3.)/data/jet/grosspeople/Volumetric/SIEMENS/pipedream2014/antsMalf/data/OASIS30/labelLists/OASIS30Labels.csv all JLF segmentation value names and their associated intensity value   
4. Performs same task as 3 but with Cortical Thickness segmentation data
5. Combines the ANTsCT segmentation and JLF segmentation volume values
6. This script identifies outliers for each JLF volume value, an outlier is identified as anything >|< 2.5 std's of the mean. It also performs a laterality check. The laterality check is performed by taking the difference of the l and r hemisphere ROI's and then dividing this by the sum of the left and right ROI's. After those values are created a 2.5 std threshold is applied to the new distribution to find images with laterality differences. 

## ANTsCT

Scripts Involved:

1. [ANTsCT PostProc Script](Waiting on @egenn's paper to be published before making code public)
2. [ANTsCT Values Prep Script](Needs to be uploaded)

Scripts Summary:

1. This script is used to calculate GMD as well as ROI wise values. The GMD procedure was taken from [Stathis'](http://egenn.github.io/ssnn.html) GMD subject space pipeline. **ADD A LINK TO HIS PAPER WHEN AVAILABLE**