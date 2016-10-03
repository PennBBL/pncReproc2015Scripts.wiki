# How PCASL time series were quantified

General Overview: Perfusion images are acquired as a time series with tagged and untagged blocks of the series. The quantified ASL image is, in layman's terms, the % intensity difference between the average of the tagged from the untagged mean perfusion. The goal of this wiki is to briefly discuss how this process was performed for the PNC reprocessing was performed for the PNC on the CFN systems.

XCP Design file: [/data/joy/BBL/projects/pncReproc2015/pcasl/xcpFiles/pcasl.dsn](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/xcpFiles/pcasl.dsn)

XCP Cohort file: /data/joy/BBL/projects/pncReproc2015/pcasl/xcpFiles/aslAllCohort.csv  

XCP Version: xcpEngine-v0.3.6-localrelease 

##1.) Preprocessing steps

The raw PCASL images were all preprocessed within the [xcpEngine](https://github.com/PennBBL/restBold). Preprocessing steps include   
1. dico  
2. prestats  
3. Co-registration   

####1.1) Preprocessing with distortion correction ("dico")

The dico module performs several features such as calculating # of clips, calculation of tSNR, and most importantly the application of the RPS map to the raw time series. Nclips is the number of voxels which have an intensity value of 4095. Note that 4095 is the maximal (12-bit) intensity value that the scanner can register; any values exceeding 4095 are automatically truncated (or "clipped"), thus this value is used to quantify number of reading errors during the acquisition of the time series. Temporal SNR is also computed on the raw time series. The creation of the rps map is documented [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps). The application of the rps map is performed by [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh) which has a brief write up which can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#2-apply-b0-maps-to-functional-and-perfusion-acquisitions). An example of the output of this procedure (a processed DICO module directory) can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/dico).

####1.2) Prestats preprocessing

The prestats module performs various steps in order to clean the data prior to co-registration and quantification, these include, discarding volumes, calculation of motion parameters, correction of the subjects motion, brain extraction, and finally applying a spatial filter. The final 8 volumes of pcasl time series are discarded. This is because the fat signal suppression from the sequence begins to fail later in the sequence. Fat suppression is used because fat has a very high T1 signal, and because the signal difference between tagged and untagged images is very small, without the fat suppression the % difference is very small. The fat signal suppression begins to deteriorate over time, to counteract for this phenomenon the final 8 TR's of the time series are discarded.  Motion parameters are calculated and registration is performed using [mcflirt](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT). Brain extraction is performed using [bet](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BET). A spatial filter is applied using [susan](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/SUSAN) with a 6 mm kernel. An example of a processed prestats module directory can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/prestats).

@arosen, I love example directory structure link, but would still describe in words what each of these images are here and throughout.  Let's talk about the best way to do this


#####1.3) Co-registration 

The coregistration brings the time series into the subjects brain extracted T1 space from the output of the [ANTsCT pipeline](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)). The registration is performed using [flirt](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FLIRT) more specifically using BBR as the cost function. An example of a processed coreg module directory can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/coreg)

## ASL Quantification

The asl module takes the input which is the filtered time series from the output of the previous three modules and outputs a quantified image. The quantification is performed by one of Mark Elliots scripts which can be found on chead @ [/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/scripts/pcasl_quant_v7_afgr.sh.](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/scripts/pcasl_quant_v7_afgr.sh) An example of a processed ASL module directory can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/asl) 

## ASL Normalization

The [norm module](https://github.com/PennBBL/restBold/blob/master/modules/norm/norm.mod) normalizes a list of inputs, which includes the quantified asl images, the reference slice, the brain mask used, as well as others, and puts them into the template space. The template used for the PNC reprocessing was the PNC specific template. Creation of the template details can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation). Normalization is performed using the transformation from the output of the [ANTsCT](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)) processing pipeline. The transformation is applied using antsApplyTransform. An example of a processed norm module can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/norm)

## ASL ROI Quantification

ROI values are produced within the [roiquant](https://github.com/PennBBL/restBold/blob/master/modules/roiquant/roiquant.mod) module. The ROI quantification is performed in the quantified ASL space. To perform this a transformation must be applied to the segmentation. Application of the transformations is dependent on the segmentation's original space. For JLF the transformation is applied to move the JLF segmentation from native structural space into asl quantified image space. This is performed using antsApplyTransformation. Following the transformation, the mean of the ROI's values is taken using [3dROIstat](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dROIstats.html) from [afni](https://afni.nimh.nih.gov/afni/about). An example of a processed roiquant module can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/pcasl/xcpExampleDirectory/roiquant)

@arosen: may want to note which segmentations you used for this up front. also may want to provide 1 line about how missing data (coverage) is handled (i.e., <50%).

# PCASL QA Metrics

General Overview: Quality assessment of PCASL images grossly involves four steps, identifying high motion time series, identifying time series with high noise, computing mean GM values, and identifying images with poor coverage. This is done to ensure that the reported values are usable and of high quality. The goal of this wiki is to discuss briefly how these tasks were performed.


## Script to combine and flag PCASL QA outliers
[Combine and identify outliers](https://github.com/PennBBL/restBold/blob/master/utils/qualityWrapper):  
`${XCPEDIR}/utils/qualityWrapper -d /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/xcpFiles/pcasl_201606231423.dsn -S 3 -m "temporalSignalNoiseRatio relMeanRMSmotion"  -M "30 0.5"  -E "0 1"`   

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

@arosen-- did you use a script to do this?

## Mean CBF Value

Generally neuroimaging perfusion values tend to be between [50-60](https://goo.gl/p4C7UN). While that value was derived from computerized topographic perfusion, it should be well understood that tissue that does not have sufficient perfusion will not be able to survive. While this may not work for subjects which may have suffered from ischemic events, subjects were flagged for poor image quality if they had generally negative or very low CBF GM values. This was done by taking the mean of the quantified pcasl image's GM using the template that the image was normalized to grey matter values. No hard cut off value is agreed upon within the BBL although 2.5 std's below the mean is generally used. 

@arosen-- can you specify which GM segment you used for calcualting mean CBF? and what was the criteria you used here? i.e., what was 2.5SD?