# N1601 QA Results
[Script for QA](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/pcasl/qa/imageQualityExplore-n1601.R):

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/pcasl/qa/imageQualityExplore-n1601.R`


## Script brief

This script QA's the n1601 asl images using the metrics listed [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL#pcasl-qa-metrics). This script requires for all of the asl images to be have been run through the [xcpEngine](https://github.com/PennBBL/restBold) and for them to be stored in:

`/data/joy/BBL/studies/pnc/processedData/pcasl/pcasl_201607291423/`

####Results
The main job of this script was to identify the images that are not useable from the n1601 cohort due to coverage, motion, poor signal, and outlier CBF values. The resulting values applied can be found below:

##### [Coverage](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-ASL#coverage)
`xCoord.a <- c(48, 57, 40, 48, 45, 30)`  
`yCoord.a <- c(29, 74, 74, 27, 105, 68)`   
`zCoord.a <- c(29, 27, 27, 32, 33, 28)`   

(Those values are indexed at 1 - fslview indexes' at 0)
Images with a value of 0 were then identified and rm'ed for coverage issues from the final voxel wise cohort. This resulted in 67 subjects being flagged. 

The final coverage mask can be found on chead @ `/data/joy/BBL/projects/pncReproc2015/pcasl/QA/n1601-QA/allNonFlaggeImage_Tmean_mul1511.nii.gz`. Which is a mask of all subjects that were not flagged based on coverage issues. 
The coverage exclude should only be applied to a voxel wise analysis. 

The final binary mask to be used for voxelwise analyses was intersected with the cortical GM prior from the template and is here:

[@arosen would place the final mask in a pcasl/masks folder as well]


ROI coverage exclusion is performed within the [roiquant](https://github.com/PennBBL/restBold/blob/master/modules/roiquant/roiquant.mod) module, where any ROI with a mode value of 0 was labeled `NA`.  Note that all mean CBF was calculated within an ROI only over non-zero voxels.  

[@arosen can you provide any rough data regarding how common this was?  would check by looking at someone who was excluded for voxelwise coverage and checking an ROI that didn't ]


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

#### PCASL Values:  

Location: /data/joy/BBL/studies/pnc/summaryData_n1601_20160823/pcasl/n1601_jlfPcaslValues.csv

Brief: This csv contains the mean CBF value for each of the JLF ROI's 

[@arosen: do we have glasser done for PCASl as well? If so would mention that in the prior document in ROIQUANT section]

#### PCASL QA Values:

Location: /data/joy/BBL/studies/pnc/summaryData_n1601_20160823/pcasl/n1601_jlfPcaslQaData.csv  

[@arosen-- would remove `jlf` from this name as is general across all pcasl data.  would also remove last col-- image path-- as it has PHI and am worried about it being emailed around]/

#### PCASL QA Values Dictionary:

Location: /data/joy/BBL/studies/pnc/summaryData_n1601_20160823/pcasl/pcaslQADataDictionary.csv

[@arosen-- would make this a tab delimited .txt file so when loads it is easier to read (commas in description lead to odd parsing).  Also `sufficient` is mis-spelled].
