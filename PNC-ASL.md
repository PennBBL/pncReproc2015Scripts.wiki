[@arosen this is great.  it gets a bit long with processing + QA, probably would split the n=1601 QA off into a separate page]


# How PCASL time series were quantified

General Overview: Perfusion images are acquired as a time series with tagged and untagged blocks of the series. The quantified ASL image is, in layman's terms, the % intensity difference between the average of the tagged from the untagged mean perfusion. The goal of this wiki is to briefly discuss how this process was performed for the PNC reprocessing on chead.

XCP Design file: [/data/joy/BBL/projects/pncReproc2015/pcasl/xcpFiles/pcasl.dsn](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/xcpFiles/pcasl.dsn)
XCP Cohort file: /data/joy/BBL/projects/pncReproc2015/pcasl/xcpFiles/aslAllCohort.csv  
XCP Version: xcpEngine-v0.3.6-localrelease 

##1.) Preprocessing steps

The raw PCASL images were all preprocessed within the [xcpEngine](https://github.com/PennBBL/restBold). Preprocessing steps include   
1. dico  
2. prestats  
3. Co-registration   

####1.1) DICO preprocessing

The dico module performs several features such as calculating # of clips, calculation of tSNR, and most importantly the application of the RPS map to the raw time series. Nclips is the number of voxels which have an intensity value of 4095, this value is used to quantify number of reading errors during the acquisition of the time series. Temporal SNR is also computed on the raw time series in order to data with low signal. The creation of the rps map is documented [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps). The application of the rps map is performed by [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh) which has a brief write up which can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#2-apply-b0-maps-to-functional-and-perfusion-acquisitions). An example of a processed DICO module directory can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/dico)

####1.2) Prestats preprocessing

The prestats module performs various steps in order to clean the data prior to co-registration and quantification, these include, discarding volumes, calculation of motion parameters, correction of the subjects motion, brain extraction, and finally applying a spatial filter. The final 8 volumes of pcasl time series are discarded. This is because the fat signal suppression from the sequence begins to fail later in the sequence. Fat suppression is used because fat has a very high T1 signal, and because the signal difference between tagged and untagged images is very small, without the fat suppression the % difference is very small. The fat signal suppression begins to deteriorate over time, to counteract for this phenomenon the final 8 TR's of the time series are discarded.  Motion parameters are calculated and registration is performed using mcflirt. Brain extraction is performed using bet. A spatial filter is applied using susan with a 6 mm kernel. An example of a processed prestats module directory can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/prestats)

#####1.3) Co-registration 

The coregistration brings the time series into the subjects brain extracted T1 space from the output of the [ANTsCT pipeline](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)). The registration is performed using flirt more specifically using BBR as the cost function. An example of a processed coreg module directory can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/coreg)

## ASL Quantification

The dico module takes the input which is the filtered time series from the output of the previous three modules and outputs a quantified image. The quantification is performed by one of Mark Elliots scripts which can be found on chead @ [/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/scripts/pcasl_quant_v7_afgr.sh.](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/scripts/pcasl_quant_v7_afgr.sh). An example of a processed ASL module direcotry can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/asl) 

## ASL Normalization

The [norm module](https://github.com/PennBBL/restBold/blob/master/modules/norm/norm.mod) normalizes a list of inputs, which includes the quantified asl images, the reference slice, the brain mask used, as well as others, and puts them into the template space. The template used for the PNC reprocessing was the PNC specific template. Creation of the template details can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation). Normalization is performed using the transformation from the output of the [AMTsCT](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)) processing pipeline. The transformation is applied using antsApplyTransform. An example of a processed norm module can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/norm)

## ASL ROI Quantification

ROI values are produced within the [roiquant](https://github.com/PennBBL/restBold/blob/master/modules/roiquant/roiquant.mod) module. The ROI quantification is performed in the quantified ASL space. To perform this a transformation must be applied to the segmentation. Application of the transformations is dependent on the segmentation's original space. For JLF the transformation is applied to move the JLF segmentation from native structural space into asl quantified image space. This is performed using antsApplyTransformation. Following the transformation, the mean of the ROI's values is taken using [3dROIstat](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dROIstats.html) from [afni](https://afni.nimh.nih.gov/afni/about). An example of a processed roiquant module can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/roiquant)


# How PCASL Images were QA'ed

[@arosen, nearly all the necessary info is here-- although some minor comments below-- but I think the separation of the description / results makes it confusing and forces the reader to jump around. I would combine the "methods" and "results" of the QA-- for a paper they will all be in the methods section.]


General Overview: Quality assessment of PCASL images involves three steps, identifying high motion time series, identifying  with high noise, and identifying images with poor coverage. This is done to ensure that the reported values are trustable, and of high quality. The goal of this wiki is to discuss briefly how these tasks were performed.

[Combine and identify outliers](https://github.com/PennBBL/restBold/blob/master/utils/qualityWrapper):  
`${XCPEDIR}/utils/qualityWrapper -d /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/xcpFiles/pcasl_201606231423.dsn -S 3 -m "temporalSignalNoiseRatio relMeanRMSmotion"  -M "30 0.5"  -E "0 1"`   

[Identify Coverage Issues](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/qa/imageQualityExplore-n1601.R):
`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/qa/imageQualityExplore.R`

## tSNR

tSNR is calculated within the DICO module of the xcpEngine. Using 3dTstat's cvarinv to detrend and compute the tSNR for every voxel. The mean tSNR for the entire brain is then calculated overall voxels within the brain. Example code can be found below:

1.) Detrend the image and calculate voxel wise tSNR

`3dTstat -cvarinv -prefix <yourDetrendedImage.nii.gz> <rawImage.nii.gz>`

2.) Compute mean tSNR

`fslstats <yourDetrendedImage.nii.gz> -k <maskOfYourImage.nii.gz> -n -m`

Based on previous work by [Ryan Hopson](https://scholar.google.com/citations?user=inUVM64AAAAJ&hl=en) a lower cut off of 30 is applied, so any image with a tSNR below 30 is determined to be of poor quality.


## Rel Mean RMS(Motion)

Motion metrics are computed from within the prestats module in the xcpEngine. relMeanRMS is computed using mcflirt when motion correction is applied within the prestats module. The value is computed from within the mcflirt command in fsl. 
Based on previous work by [Ryan Hopson](https://scholar.google.com/citations?user=inUVM64AAAAJ&hl=en) a upper cut off value of .5 is applied, so any image with a relMeanRMS value above .5 is determined to be of poor quality. 

## Coverage

Normalized images can be used to determine if there were prescription issues made during the acquisition of the stage of the sequence. Images with poor coverage generally have to be identified with some manual input. Locations of the brain such as the prefrontal cortex, temporal horns, and occipital poles, are generally areas where images can suffer due to coverage issues. 


## Mean CBF Value

Generally neuroimaging perfusion values tend to be between [50-60](https://goo.gl/p4C7UN). While that value was derived from computerized topographic perfusion, it should be well understood that tissue that does not have sufficient perfusion will not be able to survive. While this may not work for subjects which may have suffered from ischemic events, subjects were flagged for poor image quality if they had generally negative or very low CBF GM values. This was done by taking the mean of the quantified pcasl image's GM using the template that the image was normalized to grey matter values. No hard cut off value is agreed upon within the BBL although 2.5 std's below the mean is generally used. 

[@arosen-- can you specify what the 2.5 SD cutoff was? We will use it elsewhere for this sequence]

## N1601 QA Details
[Script for QA](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/qa/imageQualityExplore-n1601.R):

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/qa/imageQualityExplore-n1601.R`

[@arosen-- need link to repo]

### Script brief

This script QA's the n1601 asl images using the metrics listed above. This script requires for all of the asl images to be have been run through the [xcpEngine](https://github.com/PennBBL/restBold) and for them to be stored in:

`/data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/`

The final output of this script is the pcasl JLF mars quantification csv with quality metrics and quality flag status, the output csv can be found here:

`/data/joy/BBL/projects/pncReproc2015/pcasl/cbfValues/n1601_jlfPcasl.csv`

[@aorsen-- need to create a data dictionary for this file and link to it here, or describe each columns here in this wiki]

####Results
The main job of this script was to identify the images that are not useable from the n1601 cohort due to coverage, motion, poor signal, and outlier CBF values. The resulting values applied can be found below:

##### Coverage
`xCoord.a <- c(48, 57, 40, 48, 45, 30)`  
`yCoord.a <- c(29, 74, 74, 27, 105, 68)`   
`zCoord.a <- c(29, 27, 27, 32, 33, 28)`   

(Those values are indexed at 1 - fslview indexes' at 0)
Images with a value of 0 were then identified and rm'ed for coverage issues from the final voxel wise cohort.

[@arosen-- would provide path to final mask and note that this voxelwise flag should NOT be applied to regionally based studies where roiQuant takes care of coverage issues.  Also, would specify how many were lost here as it is not in the results table below (which is ok as it is an additional flag only used for voxelwise analyses]

##### tSNR
Any image with a tSNR below 30 was rm'ed from the final cohort

##### Rel Mean RMS(Motion)
Any image with a rel mean rms above .5 was rm'ed from the final cohort

##### Mean GM CBF
Mean CBF signal was computed using a GM mask derived from the [PNC Template](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/template). The GM prior image was thresholded at .2 and then binarized. The output binary mask can be found on chead at:

`/data/joy/BBL/studies/pnc/template/priors/prior_grey_thr20_2mm.nii.gz`

The mean GM value was then computed using fslstats, an example can be found below:

`fslstats <qautnified_and_normalized_cbf_image> -k /data/joy/BBL/studies/pnc/template/priors/prior_grey_thr20_2mm.nii.gz -M`

A CBF cut off for any subject with a mean GM CBF value below 15 was then applied to the mean values.

##### Flagging Break down table

`NameZone	Count`  
`A    		23`    
`B    		48`   
`BC		1`    
`BCD		17`    
`BCDE		1`   
`BCDF		3`    
`BD		5`    
`C		1`    
`CD		17`    
`CDF		2`    
`D		16`    
`E		3`    
`F		4`   

Name Values:  
A = pcaslNoDataExclude  
B = t1Exclude  
C = pcaslRelMeanRMSMotionExclude  
D = pcaslTSNRExclude  
E = pcaslNVolumesAcquiredExclude  
F = pcaslMeanGMValueExclude  

[@arosen-- this is fantastic.  Would supplement with a final summary which paralells the processing table-- of 1601, how many acquired, how many processed, how many usable for regional analyses, how many usable for voxelwise analyses.]