# How Anatomical Images were Processed 

General Overview: Various metrics can be derived from the anatomical T1 mprage image. The metrics of interst include but are not limited to, cortical thickness, region of interest segmentation, and gray matter density. Papers explaining the introduction to these methods can be found below:  

1. [Cortical Thickness](http://noodle.med.yale.edu/papers/tmicortex.pdf) 
2. [Image segmentation with multi-atlas labeling](http://www.sciencedirect.com/science/article/pii/S1053811906006458)  
3. [Gray Matter Density](https://www.ncbi.nlm.nih.gov/pubmed/9343609)

Each respective pipeline is expanded upon below.

## Cortical Thickness

Brief: Cortical thickness aims to find the respective voxel's distance from the white matter boundary for every cortical gray matter voxel.  This was performed on the CFN cluster for the PNC data using 
[ANTs'](https://github.com/stnava/ANTs) cortical thickness pipeline. The methods and theory behind the cortical thickness pipeline are detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/19150502). In order to perform the BBL used a plethora of scripts, these include scripts from within ants, and wrappers written specifically for BBL implementation, as well as a set of scripts to perform post processing. Find details of these scripts below.

####ANTs Scripts:

All of the following ants scripts came from this [ANTs Version](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/version.txt). These scripts can be found here on the cfn cluster:

`/data/joy/BBL/applications/ants_20151007/bin/`

An explanation of these scripts can be found below. 


The ants cortical thickness pipeline involves various steps. All of these are performed within the ants [cortical thickness pipeline](https://github.com/stnava/ANTs/blob/master/Scripts/antsCorticalThickness.sh). A brief of the steps can be found below:

  1. [Brain extraction](https://github.com/stnava/ANTs/blob/master/Scripts/antsBrainExtraction.sh)  
    Brain extraction is used in order to get a more accurate segmentation of the input anatomical image, the first step in performing this action is to bias field correct the images using ants' [N4 Bias field correction](https://www.ncbi.nlm.nih.gov/pubmed/20378467). Following bias field correction, images are brain extracted by registering a brain extraction template into the subject's structural space. This gives a rough extraction, the extraction is refined performing tissue classification using ants' atropos tool, and dilating the masks from a 3 class tissue segmentation. 
  
  2. Brain n-tissue segmentation  
  A 6 class (1.Cortical GM, 2. WM, 3. Subcortial GM, 4. CSF, 5. BrainStem, 6. Cerebellum) tissue segmentation is performed in order to successfully identify the cortical areas of the brain. This is performed by registering the template used, which in our case was the [PNC template](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation), and it's respective priors. Segmentation is again performed using ants' atropos tool, using the template priors warped into subject space.  

  3. Cortical thickness  
  Cortical thickness is computed using ants' KellyKapowski command. KellyKapowski uses the  DiReCT (diffeomorphic registration based cortical thickness) method, which is again detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/19150502).   


### BBL Specific Ants CT Pipeline Execution Scripts
Execution of the ants cortical thickness pipeline was performed by the scripts which can be found both [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) and by following the link below on chead:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/`

Scripts below are ordered in the hierarchy in which they are called, one being the highest.

1. [antsCT_call.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCT_call.sh)  
  This script was used to wrap up the individual ants ct calls. Execution of this script can be performed by calling:

  `antsCT_call.sh </path/to/your/cohort.csv> <# of people submitting script> <your index/# of people submitting script>`  
   
  </path/to/your/cohort.csv> is a csv containing 3 columns, this columns are bblid,scanid,dateid
  <# of people submitting script> is a a integer of the total number of people the ants ct job submission will be split apart of.   
  <your index> is a value ranging from 1 - # of people submitting script, it indicates which portion of the cohort file you will be submitting to the grid.  

2. [antsCT_sge.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCT_sge.sh)  
   This script is called from within the antsCT_call.sh command and it submits the ants ct shell pipeline to the sge grid.
   The antsCT call is detailed below:  
  
`/data/joy/BBL/applications/ants_20151007/bin/antsCorticalThickness.sh \`  
`   -d 3 \`  
`   -a ${input} \`  
`   -e /data/joy/BBL/studies/pnc/template/template.nii.gz \`  
`   -m /data/joy/BBL/studies/pnc/template/templateMask.nii.gz \`  
`   -f /data/joy/BBL/studies/pnc/template/templateMaskDil.nii.gz \`  
`   -p /data/joy/BBL/studies/pnc/template/priors/prior_00%d.nii.gz \`  
`   -w 0.2 \`  
`   -t /data/joy/BBL/studies/pnc/template/pnc_template_brain.nii.gz \`  
`   -o /data/joy/BBL/projects/pncReproc2015/antsCT/${bblid}/${dovisit}x${scanid}/`  
  
Flags Explanation can be found below:  
-d: Is the dimensionality of the input image.  
-a: This is the input raw image, these images can be found by following the path below:  
`/data/joy/BBL/studies/pnc/rawData/<bblid>/<datexscanid>/mprage/<bblid>_<datexscanid>_t1.nii.gz`  
-e: This is the **non brain extracted** template image, creationg is detailed [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation)  
-m: Template brain extraction mask  
-f: Template dialted brain extraction mask  
-p: Template 6 class tissue priors  
-w: Template prior weighting to use  
-t: Brain extracted template  
-o: Output file root  

### ANTs CT Post Proc Scripts
Post processing of the ANTsCT output was required in order to perform several tasks in relation to cortical thickness values. This tasks include, production of ROI cortical thickness values, and normalization of the cortical thickness values into template space using the transformation computed during the cortical thickness pipeline. These actions were performed by a hierarchy of scripts which are detailed below, 1 indicates the highest level script submitted. All of these can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) in the repo, and also by following the link on chead found below:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/`

1. [submitWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/submitWrapper.sh)  
  This script is used to submit an array job for all of the ants CT post processing jobs required to run given the input subject csv. The cohort list is a csv with 3 columns, these columns are the bblid, scanid, and the dateid. This script can be submitted by running what can be found below:  

`/bin/bash submitWrapper.sh`  

2. [runCombineWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/runCombineWrapper.sh)  
  This scripts is called from within the submitWrapper.sh script and is used to wrap up the post processing script call. It should not be called from outside of the submitWrapper.sh script. 

3. [antsCTPostProcAndGMD.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh)  
  This script is used to produce the CT values, and also GMD values. GMD value production will be expanded upon further below in this wiki. The inputs to this script can be found below as well as an example call:

`antsCTPostProcAndGMD.sh -d /data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/`
`  -o atropos3class.nii.gz`
`  -p /data/joy/BBL/studies/pnc/processedData/structural/jlf/<bblid>/<datexscanid>/<bblid>_<datexscanid>_jlfLabels.nii.gz`
`  -P JLF`
`  -t /data/joy/BBL/studies/pnc/template/pnc_template_brain.nii.gz`
  
Flags Explanation:  
-d: This is the path to the subject's antsCT output directory
-o: This is the output image name root  
-p: This is a path to the subject's parcellation for which to compute the CT values over  
-P: This is the name of the directory that the CT values will be stored in  
-t: The brain extracted template used for the ants CT pipeline

## Image segmentation with multi-atlas labeling

Brief: Segmenting an image with multiple atlas images requires registering a set of segmented atlases into the subject's anatomical space. A algorithm is then used in order to combine the multiple atlases into one segmented image. The algorithm of interest utilized in order to segment the PNC data was [joint label fusion](https://www.ncbi.nlm.nih.gov/pubmed/24319427). The atlas set with the segmented images was the [OASIS](http://www.oasis-brains.org/) label set. These images can be found on chead by following the link below:

`/data/joy/BBL/labelSets/OASIS30/`

A plethora of scripts were utilized in order to acquire the image's segmentation these include scripts from within ANTs' release, and BBL internal scripts. The ants version information can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/version.txt), the ants specific binary images can be found by following the path found below on chead:

`/data/joy/BBL/applications/ANTsJLF_201603/bin`

The input provided to run JLF on chead for the PNC were the brain extracted images from the output of the ants CT pipeline.

### BBL JLF Execution Scripts
The bbl wrote various scripts in order to wrap up the execution of the joint label fusion process. These scripts were in charge of submitting the required calls to the sge grid in an efficient an parallel method. These scripts are listed below in a hierarchy, 1 being the highest level script to call. Find details of these scripts below, they can be found in the BBL repo [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/procScripts) and on the chead cluster by following the link below:  

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/jlf/procScripts`

1. [submitWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/submitWrapper.sh) 
  This script is used to submit an array of JLF jobs to the basic.q and all.q on the cfn cluster. A correct call for this script can be found below:
  `submitWrapper.sh 1`
  The 1 indicates the value of a cohort csv which points to the subjects for which the sge array will cycle through and perform JLF on. These csv's can be found by following the link below:
  `/data/joy/BBL/projects/pncReproc2015/jlf/cohortList/`
The cohort list is a text file which contains one row of subject's <bblid>/<datexscanid>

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

Input Explanation:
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

[Joint label fusion](https://www.ncbi.nlm.nih.gov/pubmed/24319427) is a system to apply a ROI label to a anatomical image using a registration based segmentation method. The required input in order to run JLF following the BBL's steps are a brain extracted image from the output of the [ANTsCT pipeline](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT).

JLF Also required a specific ANTs build which can be found on chead here:

`/data/joy/BBL/applications/ANTsJLF_201603/`

The hierarchy of scripts required to call ants JLF is as follows 1 being the highest level script which is called:

1. [submitWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/submitWrapper.sh)  
2. [run_JLF_wrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/run_JLF_wrapper.sh)
3. [antsJLF_OASIS30CustomSubset_afgr.pl](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/antsJLF_OASIS30CustomSubset_afgr.pl)
4. [antsJointLabelFusion.sh](https://github.com/stnava/ANTs/blob/master/Scripts/antsJointLabelFusion.sh)

In order to submit JLF jobs in bulk to [CFN's](https://cfn.upenn.edu/index.htm) sge grid run the submitWrapper script as follows:

`submitWrapper.sh 1`

This script can be run on a subject specific basis. It requires 5 inputs which will be detailed further below. An example call can also be found below:


Example Call:  
`antsJLF_OASIS30CustomSubset_afgr.pl`  
  `/your/input/brain/extrcated/image.nii.gz` # 1  
  `/your/output/file/root` # 2  
  `1` # 3  
  `0` # 4  
  `Younger24` # 5  

Input Explanation:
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



## GMD

GMD values are actually the results from a soft segmentation of a structural image. A soft segmentation is a set of probability for each voxel belonging into a hard label. The sum of a set of probability labels will equal to 1 for each voxel within a masked area. The soft segmentation used to produce the GMD values came from [Atropos](https://www.ncbi.nlm.nih.gov/pubmed/21373993) tool which is part of the [ANTs](https://github.com/stnava/ANTs/) toolkit.

The GMD processing is dependent upon the completion of the ANTsCT pipeline, following the completion of cortical thickness processing GMD and CT values were produced using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh) which closely follows the logic of the [roiquant](https://github.com/PennBBL/restBold/blob/master/modules/roiquant/roiquant.mod). The logic behind the atropos segmentation technique came from [Stathis](http://egenn.github.io/ssnn.html), who was motivated to produce a prior free GMD value. This is performed by initializing the segmentation of the anatomical image's 3 tissue classes with priors from the output of k-means. This allows us to derive GMD values in subject space which allows us to avoid any forms of interpolation, or smoothing, which may alter GMD values. **ADD A LINK TO STATHIS' PAPER WHEN PUBLISHED** 

The [GMD post processing script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh) was run on chead using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/submitWrapper.sh). An example for how to call this script can be found below:

`/bin/bash submitWrapper.sh` 

## Structural Module

A structural xcp module was produced although for the n1601 each of these modalities were produced using the methodology found above. The structural module was written in order to wrap up the goals of the CT, GMD, and JLF specific pipelines. The structural module can be found [here](https://github.com/PennBBL/restBold/blob/master/modules/structural/structural.mod). 