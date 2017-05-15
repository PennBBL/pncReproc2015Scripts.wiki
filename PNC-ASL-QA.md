# N1601 QA Results
[Script for QA](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/qa/imageQualityExplore-n1601.R):

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/qa/imageQualityExplore-n1601.R`


## Script brief

This script QA's the n1601 asl images using the metrics listed [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL#pcasl-qa-metrics). This script requires for all of the asl images to be have been run through the [xcpEngine](https://github.com/PennBBL/restBold) and for them to be stored in:

`/data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/`

#### Results
The main job of this script was to identify the images that are not useable from the n1601 cohort due to coverage, motion, poor signal, and outlier CBF values. The resulting values applied can be found below:

##### [Coverage](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL#coverage)
`xCoord.a <- c(48, 57, 40, 48, 45, 30)`  
`yCoord.a <- c(29, 74, 74, 27, 105, 68)`   
`zCoord.a <- c(29, 27, 27, 32, 33, 28)`   

(Those values are indexed at 1 - fslview indexes' at 0)
Images with a value of 0 were then identified and rm'ed for coverage issues from the final voxel wise cohort. This resulted in 67 subjects being flagged. 

The final coverage mask can be found on chead @ 

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/pcasl/n1601_PcaslCoverageMask.nii.gz`.

@arosen this path seems broken 

 Which is a mask of all subjects that were not flagged based on coverage issues. The coverage exclude should only be applied to a voxel wise analysis. 

ROI coverage exclusion is performed within the [roiquant](https://github.com/PennBBL/restBold/blob/master/modules/roiquant/roiquant.mod) module, where any ROI with a mode value of 0 was labeled `NA`.  Note that all mean CBF was calculated within an ROI only over non-zero voxels. Although this issue did not occur. 


##### [tSNR](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL#tsnr)
Any image with a tSNR below 30 was rm'ed from the final cohort. This resulted in 61 subjects being excluded for tSNR alone. 

##### [Rel Mean RMS(Motion)](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL#rel-mean-rmsmotion)
Any image with a rel mean rms above .5 was rm'ed from the final cohort. This result in 42 subjects being excluded for tSNR alone.

##### [Mean GM CBF](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL#mean-cbf-value)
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

##### Final N Breakdown
*Total Acquired*: 1578  
*Total Processed*: 1578  
*Total Useable for ROI wise studies*:1460  
*Total Useable for voxelwise studies*:1406  

## Script Output

This script has two output CSV's the first is the PCASL values using the JLF segmentation, and the second is the PCASL QA values, find details about both below:

#### Regional PCASL Values:  

These csv contains the mean CBF value for each of the JLF ROI's   

JLF Location: /data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/asl/n1601_jlfAntsCTIntersectionPcaslValues_20170306.csv

Glasser Location: /data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/asl/n1601_glasserPcaslValues_20161014.csv


#### PCASL QA Values:

This csv conatins the QA variables and their respective values, as well as exclusion flags 

Location: /data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/asl/n1601_PcaslQaData_20170403.csv 

#### PCASL QA Values Dictionary:

Location: /data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/asl/pcaslQADataDictionary.txt

# Longitudinal QA Process
[Script for QA](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/qa/imageQualityExplore-n2416.R): `/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/qa/imageQualityExplore-n2416.R` 

### Script brief:  

This script applies the same previously mentioned metrics to the n2416 longitudinal sample. The output from this script is detailed below.  

##### Flagging Break down table

`NameZone	Count`  
`A    		2`  
`AB             35`  
`ABC            1`      
`ABD    	3`     
`ABDE		2`    
`ABE		4`    
`B		29`   
`BD		2`    
`BE		1`    
`C		6`    
`D		97`      
`E		3`  

Name Values:   
A = pcaslRelMeanRMSMotionExclude  
B = pcaslTSNRExclude  
C = pcaslNVolumesAcquiredExclude  
D = pcaslCoverageExclude   
E = pcaslMeanGMValueExclude   

##### Final N Breakdown
*Total Acquired*: 2385  
*Total Processed*: 2385   
*Total Useable for ROI wise studies*: 2295    
*Total Useable for voxelwise studies*: 2202 

# Regression testing

In order to ensure the replicability of PCASL processing outputs, a subsample of 19 subjects was selected at random from among the members of the PCASL cohort that were not flagged on the basis of image quality. The output for these subjects can be found here:  

`/data/joy/BBL/studies/pnc/processedData/pcasl/pcaslReplication`   

Next, the full processing pipeline was repeated for these 19 subjects. Voxelwise and ROI-wise PCASL values were compared across the original and repeated outputs of the processing stream for all subjects in the subsample.

To compare voxelwise values, the [FSLCC](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Fslutils) tool was used to compute spatial cross-correlation between each matching pair of quantified images on a voxelwise basis. This was computed for both subject-space and normalised images. To compare ROI-wise values, the `diff` tool was used to determine whether ROI-wise quantifications estimated by the 

```
for s in $subj
do
echo "${s} Voxelwise cross-correlation: Subject-specific quantification, subject space"
fslcc /data/joy/BBL/studies/pnc/processedData/pcasl/pcaslReplication/${s}/asl/*aslQuantSST1.nii.gz /data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/${s}/asl/*aslQuantSST1.nii.gz
echo "${s} Voxelwise cross-correlation: Standard quantification, subject space"
fslcc /data/joy/BBL/studies/pnc/processedData/pcasl/pcaslReplication/${s}/asl/*aslQuantStdT1.nii.gz /data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/${s}/asl/*aslQuantStdT1.nii.gz
echo "${s} Voxelwise cross-correlation: Subject-specific quantification, standard space"
fslcc /data/joy/BBL/studies/pnc/processedData/pcasl/pcaslReplication/${s}/norm/*asl_quant_ssT1Std.nii.gz /data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/${s}/norm/*asl_quant_ssT1Std.nii.gz
echo "${s} Voxelwise cross-correlation: Standard quantification, standard space"
fslcc /data/joy/BBL/studies/pnc/processedData/pcasl/pcaslReplication/${s}/norm/*asl_quant_stdT1Std.nii.gz /data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/${s}/norm/*asl_quant_stdT1Std.nii.gz
echo "${s} ROI-wise quantification: Standard quantification"
diff /data/joy/BBL/studies/pnc/processedData/pcasl/pcaslReplication/${s}/asl/roi/JLF/*_JLF_val_asl_quant_stdT1.1D /data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/${s}/asl/roi/JLF/*_JLF_val_asl_quant_stdT1.1D
echo "${s} ROI-wise quantification: Subject-specific quantification"
diff /data/joy/BBL/studies/pnc/processedData/pcasl/pcaslReplication/${s}/asl/roi/JLF/*_JLF_val_asl_quant_ssT1.1D /data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/${s}/asl/roi/JLF/*_JLF_val_asl_quant_ssT1.1D
done
```