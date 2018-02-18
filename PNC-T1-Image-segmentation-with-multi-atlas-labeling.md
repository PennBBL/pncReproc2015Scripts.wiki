# How Anatomical Images were Processed 

General Overview: Various metrics can be derived from the anatomical T1 mprage image. One such metric is a multi-atlas segmentation, which can be used to estimate volumetric ROI information for a specific subject. The goal of this wiki page is to briefly explain how this was performed for the PNC T1 data. A brief introduction for how multi atlas segmentation was performed can be found [here](http://www.sciencedirect.com/science/article/pii/S1053811906006458).

## Scripts involved  

In brief: Segmenting an image with multiple atlas images requires registering a set of segmented atlases into the subject's anatomical space. A algorithm is then used in order to combine the multiple atlases into one segmented image. The algorithm of interest utilized in order to segment the PNC data was [joint label fusion](https://www.ncbi.nlm.nih.gov/pubmed/24319427). The atlas set with the segmented images was the [OASIS](http://www.oasis-brains.org/) label set. These images can be found on chead by following the link below:

`/data/joy/BBL/labelSets/OASIS30/`

An index of these labels is present and that folder and called `jlf_lookup.csv`.

A set of scripts were utilized in order to acquire the subject specific image segmentations, these include scripts from within ANTs' release, and BBL internal scripts. The ants version information can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/version.txt), the ants specific binary images can be found by following the path found below on chead:

`/data/joy/BBL/applications/ANTsJLF_201603/bin`

PLEASE NOTE: This is a different version of ANTs than was used for the [ANTsCT pipeline](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs#cortical-thickness) on the PNC. A separate version of ants was used due to some registration performance adjustments made to the [SyN registration pipeline](https://github.com/stnava/ANTs/blob/master/Scripts/antsRegistrationSyN.sh) by [Dr. Phil Cook](https://scholar.google.com/citations?user=Nhl7_a0AAAAJ).

The input provided to run JLF on chead for the PNC were the brain extracted images from the output of the ants CT pipeline which is detailed [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs#cortical-thickness).

### BBL JLF Execution Scripts
The bbl wrote various scripts in order to wrap up the execution of the joint label fusion process. These scripts were in charge of submitting the required calls to the sge grid in an efficient and parallel method. These scripts are listed below in a hierarchy, 1 being the highest level script to call. Find details of these scripts below, they can be found in the BBL repo [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/procScripts) and on the chead cluster by following the link below:  

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/jlf/procScripts`

1. [submitWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/submitWrapper.sh) 
  This script is used to submit an array of JLF jobs to the basic.q and all.q on the cfn cluster. A correct call for this script can be found below:  
  `submitWrapper.sh 1`  
  The 1 indicates the value of a cohort csv which points to the subjects for which the sge array will cycle through and perform JLF on. These csv's can be found by following the link below:
  `/data/joy/BBL/projects/pncReproc2015/jlf/cohortList/`
The cohort list is a text file which contains one row of subject's "bblid/datexscanid"

2. [run_JLF_wrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/run_JLF_wrapper.sh)  
  This script is called within the submitWrapper.sh script and should not be called individually. It is used to wrap up the preceding scripts calls within the sge array submission architecture. 

3. [antsJLF_OASIS30CustomSubset_afgr.pl](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/antsJLF_OASIS30CustomSubset_afgr.pl)  
  This script is used to submit the ants JLF pipeline to the sge grid using the specified OASIS atlas label subset's. An example call for this script can be found below:
Example Call:  
`antsJLF_OASIS30CustomSubset_afgr.pl`  
`  /your/input/brain/extrcated/image.nii.gz` # 1  
`  /your/output/file/root` # 2  
`  1` # 3  
`  0` # 4  
`  Younger24` # 5  

Flags Explanation:  
* 1. This is the brain extracted image from the output of the ants CT pipeline  
* 2. This is the file root which will be prepended to your output  
* 3. This binary flag indicates if your subject has been skull stripped or not  
* 4. This binary flag indicates if the transformed images should be removed or kept after pipeline completion  
* 5. This indicates the subset that should be used, for BBL PNC processing the subset of interest was the Younger 24 cohort. Details of this cohort can be found below: 

  Sex   
  F:16  
  M: 8   

 Age  
 Min.   :18.00  
 1st Qu.:20.00          
 Median :22.50  
 Mean   :24.96  
 3rd Qu.:28.25  
 Max.   :45.00  

### ANTs Joint Label Fusion Pipeline
Ants releases a bash wrapper for all of the prerequisite steps in order to perform joint label fusion. This script can be found on the ants repo [here](https://github.com/stnava/ANTs/blob/master/Scripts/antsJointLabelFusion.sh). The pipeline used for the PNC processing can be found on chead by following the link below:

`/data/joy/BBL/applications/ANTsJLF_201603/bin/antsJointLabelFusion_afgr.sh`  

The script above wraps up the steps below. An example of how to call the pipeline and explanation of the provided scripts can be found further below:  

1. Register all images to the image that you would like to label. This step is performed using ants' [antsRegistrationSyN.sh](https://github.com/stnava/ANTs/blob/master/Scripts/antsRegistrationSyN.sh) pipeline. This is performed for each atlas and label set within the subset of the OASIS labels specified within the [antsJLF_OASIS30CustomSubset_afgr.pl](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/antsJLF_OASIS30CustomSubset_afgr.pl) call.   
2. Perform the joint label fusion by running all of the registered images and label sets through the antsJointLabelFusion command. The default parameters were used when running this script through the ants JLF pipeline. This command can be found by following the path below on chead:

`/data/joy/BBL/applications/ANTsJLF_201603/bin/antsJointFusion `


An example call for the antsJointLabelFusion_afgr.sh can be found below as well as explanation of the input flags:

Example Call:    
`antsJointLabelFusion_afgr.sh -d 3`  
`  -q 0`  
`  -f 0`  
`  -j 2`  
`  -k 0`  
`  -t <yourBrainToSegment.nii.gz>`  
`  -o </your/output/file/root>`  
`  -c 1`  
`  -g <atlastToWarpToYourImage0.nii.gz>`  
`  -l <atlasLabelsToWarpToYourImage0.nii.gz>`  
`  -g <atlastToWarpToYourImage1.nii.gz>`  
`  -l <atlasLabelsToWarpToYourImage1.nii.gz>`  
`  -g <atlastToWarpToYourImageN.nii.gz>`  
`  -l <atlasLabelsToWarpToYourImageN.nii.gz>`    

Flags Explanation:  
-d: This indicates the dimensionality of your input image to segment    
-q: A binary flag indicating if quick registration should be used   
-f: A binary flag indicating if float precision should be used   
-j: Number of CPU cores to use     
-k: A binary flag indicating if flags should be kept or rm'ed at the end of the pipeline  
-t: The brain extracted image from the output of the ants CT image that you would like to have segmented   
-o: The output file root that will be prepended to your output segmented image   
-c: A value indicating to use the sge grid to run the registration process in parallel  
-g: This value is accepted multiple times and should have the atlas intensity image that you would like to register to your input image  
-l This value is accepted multiple times and should have the atlas label set for which you would like to register to your input image  

### WM Lobular Segmentation  
Because the OASIS labels used to segment the images did not contain white matter lobular segmentations a joint label fusion wm segmentation script had to be written in order to perform this task. This scritp computes the distance for each voxel and then assigns it toe the closest lobe for the WM segmentation, based on lobular definitions from the output of [Dr. Phil Cook](https://scholar.google.com/citations?user=Nhl7_a0AAAAJ)'s lobular definition script. The scripts can be found with instructions for how to call them and breif for what they do further below, they exist in a hierarchy and are detailed with 1 indicating the highest level call script. All of the associated scripts can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/wmSegmentation) in the bbl repository and by following the path on chead which can be found below.:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/jlf/wmSegmentation`

1.) [createDistanceMetricsMask.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/wmSegmentation/createDistanceMetricsMask.sh)
  This shell script requires the output from the JLF pipeline as the input and returns a white matter segmented label set. It wraps up various tasks which includes, creating the lobar segmented image, computing distance for each WM voxels inclusion into the lobar segmentation, and returning the lobe value for which the corresponding white matter voxel belongs to based on distance. Distance is computed by using the ants ImageMath command. The distance metric being used is the "Danielson Distance Transform" which is equivalent to a [euclidean distance](http://homepages.inf.ed.ac.uk/rbf/HIPR2/metric.htm). A more in depth description of the distance metric can be found [here](http://webstaff.itn.liu.se/~stegu/JFA/Danielsson.pdf). An example call for how to create the WM segmentation can be found below:

`createDistanceMetricMask.sh <yourJLFLabelImage.nii.gz> <yourOutputWMSegmentedImage.nii.gz>`  

2.) [oasisLabelsToLobar.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/wmSegmentation/oasisLabelsToLobar.sh)  
This script written by [Dr. Phil Cook](https://scholar.google.com/citations?user=Nhl7_a0AAAAJ) takes the output labeled JLF image and returns a 6 class lobar segmentation. The lobes include:
  1. Limbic  
  2. Insular  
  3. Frontal  
  4. Parietal  
  5. Occipital  
  6. Temporal  

An example call for the how to seperate a jlf label set image into lobes can be found below:
`oasisLabelsToLobar.sh <yourJLFLabelImage.nii.gz> <yourOutputLobeSegmentation.nii.gz>`

3.) [findMaskMinimum.R](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/wmSegmentation/findMaskMinimum.R)

This script assigns a lobe based on the distance metric computed from within the createDistanceMetricMask.sh script based on the minimum value. One important process in the execution of this was dealing with voxels that are equal distance from two separate lobes, in order to deal with this nearest neighbor interpolation was performed. This script should not be called individually, and should only called from within the createDistanceMetricMask.sh script. 


### Output

The output from the BBL's implementation of the joint label fusion pipeline can be found on chead by following the path below:

`/data/joy/BBL/studies/pnc/processedData/structural/jlf/<bblid>/<datexscanid>`

Contents of subject's specific time point processing can be found below:

```
*_jlfLabels.nii.gz            The labeled image from the output of the JLF pipeline
*_jlfIntensity.nii.gz         The intensity image from the output of the JLF pipeline 
*_jlfWmSeg.nii.gz             The labeled WM lobular segmenation image from the output of the WM post processing script
*jlf10??_?_*_log.txt          This is a text file which contains the input and output information for the registration called for each specific label set template from within the OASIS label sets
*jlf10??_?_*_qsubLog.txt      This is the error output from the associated ants registration call
*jlfJLF.sh : This is the joint label fusion command called for the specific subject
*jlfantsJointFusionLog.txt   This is the output for the subject's joint label fusion command call
```  

### Displaying JLF results

This is still a work in progress, and will be updated moving forwards. Displaying statistical effects in the OASIS label set can be displayed on a scalar basis using the PNC tempalte, which was run through JLF.  

 /data/joy/BBL/studies/pnc/template/jlf/Younger24/pncTemplateJLF_Labels.nii.gz


## How to report this multi-atlas labelling procedure in the method section of a paper

### T1 image processing and multi-atlas labeling
T1 images were processed using tools included in ANTs (Tustison et al., 2014).  Brain extraction was guided using a study-specific set of tissue priors; bias-field correction used N4 (Tustison et al., 2010).  In order to parcellate the brain into anatomically-defined regions, we used an advanced multi-atlas labelling approach.  Specifically, 24 young adult T1 images from the OASIS data set that were manually labeled by Neuromorphometrics, Inc. (http://Neuromorphometrics.com/) were registered to each subject’s T1 image using the top-performing SyN diffeomorphic registration  (Klein et al., 2010; Avants et al., 2011).  These label sets were synthesized into a final parcellation using joint label fusion (Wang et al., 2012).

#### References

Avants, B.B., Tustison, N.J., Song, G., Cook, P.A., Klein, A., and Gee, J.C. (2011). A reproducible evaluation of ANTs similarity metric performance in brain image registration. Neuroimage 54, 2033-2044.

Klein, A., Ghosh, S.S., Avants, B., Yeo, B.T.T., Fischl, B., Ardekani, B., Gee, J.C., Mann, J.J., and Parsey, R.V. (2010). Evaluation of volume-based and surface-based brain image registration methods. Neuroimage 51, 214-220.

Tustison, N.J., Avants, B.B., Cook, P.A., Zheng, Y., Egan, A., Yushkevich, P.A., and Gee, J.C. (2010). N4ITK: improved N3 bias correction. IEEE Trans Med Imaging 29, 1310-1320.

Tustison, N.J., Cook, P.A., Klein, A., Song, G., Das, S.R., Duda, J.T., Kandel, B.M., van Strien, N., Stone, J.R., Gee, J.C., and Avants, B.B. (2014). Large-scale evaluation of ANTs and FreeSurfer cortical thickness measurements. Neuroimage 99, 166-179.

Wang, H., Suh, J.W., Das, S.R., Pluta, J.B., Craige, C., and Yushkevich, P.A. (2013). Multi-atlas Segmentation with Joint Label Fusion. IEEE Trans Pattern Anal Mach Intell 35, 611–623.