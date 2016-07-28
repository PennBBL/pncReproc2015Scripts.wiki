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

Scripts and their calls:

`${XCPEDIR}/utils/qualityWrapper -d /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/xcpFiles/pcasl_201606231423.dsn -S 3 -m "temporalSignalNoiseRatio relMeanRMSmotion"  -M "30 0.5"  -E "0 1"`   