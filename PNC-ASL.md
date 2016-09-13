# How PCASL time series were quantified

General Overview: Perfusion images are acquired as a time series with tagged and untagged blocks of the series. The quantified ASL image is, in layman's terms, the % difference between the average of the tagged from the untagged mean perfusion. The goal of this wiki is to briefly discuss how this process was performed for the PNC reprocessing on chead.

XCP Design file: /data/joy/BBL/projects/pncReproc2015/pcasl/xcpFiles/pcasl.dsn  
XCP Cohort file: /data/joy/BBL/projects/pncReproc2015/pcasl/xcpFiles/aslAllCohort.csv  
XCP Version: xcpEngine-v0.3.6-localrelease 

##1.) Preprocessing steps

The raw PCASL images were all preprocessed within the [xcpEngine](https://github.com/PennBBL/restBold). Preprocessing steps include 
1. dico  
2. prestats  
3. Co-registration   

####1.1) DICO preprocessing

The dico module performs several features such as calculating # of clips, calculation of tSNR, and most importantly the application of the RPS map to the raw time series. Nclips is the number of voxels which have an intensity value of 4095, this value is used to quantify number of reading errors during the acquisition of the time series. Temporal SNR is also computed on the raw time series. The creation of the rps map is documented [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps). The application of the rps map is performed by [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh) which has a brief write up which can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#2-apply-b0-maps-to-functional-and-perfusion-acquisitions).

####1.2) Prestats preprocessing

The prestats module performs various steps in order to clean the data prior to co-registration and quantification, these include, discarding volumes, calculation of motion parameters, correction of the subjects motion, brain extraction, and finally applying a spatial filter. The final 8 volumes of pcasl time series are are discarded. These is because the fat signal suppression from the sequence begins to fail. Fat suppression is used because fat has a very high T1 signal, and because the signal difference between tagged and untagged images is very small, without the fat suppression the % difference is very small. The fat signal suppression begins to deteriorate over time, to counteract for this phenomenon the final 8 TR's of the time series are discarded.  Motion parameters are calculated and registration is performed using mcflirt. Brain extraction is performed using bet. A spatial filter is applied using susan with a 6 mm kernal. 

#####1.3) Co-registration 

The coregistration brings the time series into the subjects brain extracted T1 space from the output of the [ANTsCT pipeline](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT))

## ASL module

The dico module takes the input which is the filtered time series from the output of the previous three modules and outputs a quantified image. The quantifacation is performed by one of Mark Elliots scripts which can be found on chead @ /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/scripts/pcasl_quant_v7_afgr.sh. 

# How PCASL Images were QA'ed

General Overview: Quality assessment of PCASL images involves three steps, identifying high motion time series, identifying  with high noise, and identifying images with poor coverage. This is done to ensure that the reported values are trustable, and of high quality. The goal of this wiki is to discuss briefly how these tasks were performed.

Combine and identify outliers:  
`${XCPEDIR}/utils/qualityWrapper -d /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/xcpFiles/pcasl_201606231423.dsn -S 3 -m "temporalSignalNoiseRatio relMeanRMSmotion"  -M "30 0.5"  -E "0 1"`   

Identify Coverage Issues:
`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/qa/imageQualityExplore.R`

## tSNR

Images with high noise and/or low signal were identified within the qualityWrapper util which can be found in the xcpEngines utility file. A cut off for images with tSNR below 30 was used as this was the norm for previous QA methods. The tSNR was calculated from within the dico module of the xcpPipline


## Rel Mean RMS(Motion)

Images with high motion were identified within the same qualityWrapper util in the xcpEngine. Images with a mean rms greater then .5 were flagged as high motion images. The rel mean rms was calculated from within the dico module of the xcpPipeline 

## Coverage

Images with poor coverage were identified using the normalized standardized PCASL mask. Masks that did not contain either the occipital pole or the inferior temporal lobes were marked as images with poor coverage, this process was done within the imageQualityExplore.R script although the final inclusion mask was decided upon manually.

## N1601 QA
Script for QA:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/qa/imageQualityExplore-n1601.R`

### Script brief

This script QA's the n1601 asl images using the metrics listed above. This script requires for all of the asl images to be have been run through the [xcpEngine](https://github.com/PennBBL/restBold) and for them to be stored in:

`/data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/`

The final output of this script is the pcasl JLF mars quantification csv with quality metrics and quality flag status, the output csv can be found here:

`/data/joy/BBL/projects/pncReproc2015/pcasl/cbfValues/n1601_jlfPcasl.csv`

####Results
The main job of this script was to identify the images that are not useable from the n1601 cohort due to coverage, motion, poor signal, and outlier CBF values. The resulting values applied can be found below:

##### Coverage
`xCoord.a <- c(48, 57, 40, 48, 45, 30)`  
`yCoord.a <- c(29, 74, 74, 27, 105, 68)`   
`zCoord.a <- c(29, 27, 27, 32, 33, 28)`   

(Those values are indexed at 1 - fslview indexes' at 0)
Images with a value of 0 were then identified and rm'ed for coverage issues from the final voxel wise cohort.
A breakdown of all of the flagging reasons can be found below:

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

`NameZone	N_lists	Count`  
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