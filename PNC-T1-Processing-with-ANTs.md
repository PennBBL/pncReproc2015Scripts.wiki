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
  Cortical thickness is computed using ants' antsJointFusion  command. antsJointFusion  uses the  DiReCT (diffeomorphic registration based cortical thickness) method, which is again detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/19150502).   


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
  
Flags Explanation:   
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

### Outputs

Output for the BBL's implementation of the ants CT pipeline can be found here:

`/data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/<bblid>/<datexscanid>`

Contents of subject's specific time point processing can be found below:


```shell
* **BrainExtractionMask.nii.gz** : A binary voxelwise mask indicating whether each voxel of the structural acquisition represents brain tissue.
* **BrainNormalizedToTemplate.nii.gz** : The structural image, warped into template space.
* **BrainSegmentation0N4.nii.gz** : A bias-field corrected version of the structural image. Why it is labelled as "segmentation" is not evident at this time.
* **BrainSegmentationConvergence.txt** : A text file documenting iterations of the segmentation process prior to its convergence. It is unclear what this might be used for.
* **BrainSegmentation.nii.gz** : A deterministic segmentation of the brain into tissue classes.
* **BrainSegmentationPosteriors1.nii.gz** : A probabilistic map of cerebrospinal fluid in the subject's structural space.
* **BrainSegmentationPosteriors2.nii.gz** : A probabilistic map of cortical grey matter in the subject's structural space.
* **BrainSegmentationPosteriors3.nii.gz** : A probabilistic map of cerebral white matter in the subject's structural space.
* **BrainSegmentationPosteriors4.nii.gz** : A probabilistic map of subcortical grey matter in the subject's structural space.
* **BrainSegmentationPosteriors5.nii.gz** : A probabilistic map of the brainstem in the subject's structural space.
* **BrainSegmentationPosteriors6.nii.gz** : A probabilistic map of the cerebellum in the subject's structural space.
* **BrainSegmentationTiledMosaic.png** : Slices of the probabilistic segmentation overlaid on the subject's structural image.
* **CorticalThickness.nii.gz** : The computed voxelwise cortical thickness, in the subject's structural space.
* **CorticalThicknessNormalizedToTemplate.nii.gz** : The computed voxelwise cortical thickness, in template space.
* **CorticalThicknessTiledMosaic.png** : Slices of the cortical thickness map overlaid on the subject's structural image.
* **ExtractedBrain0N4.nii.gz** : The bias field-corrected image containing only brain voxels.
* **RegistrationTemplateBrainMask.nii.gz** : A binary-valued voxelwise image indicating whether each voxel of the template corresponds to brain tissue.
* **sge** : If this directory exists in the ANTsCT output, then it contains logs of the ANTs Cortical Thickness routine.
* **SubjectToTemplate0GenericAffine.mat** : Affine transform from the subject's structural space into template space
* **SubjectToTemplate1Warp.nii.gz** : Diffeomorphic warp transform from the subject's structural space into template space
* **SubjectToTemplateLogJacobian.nii.gz** : It's important, but I don't know why.
* **TemplateToSubject0Warp.nii.gz** : Diffeomorphic warp transform from template space into the subject's structural space
* **TemplateToSubject1GenericAffine.mat** : Affine transform from template space into the subject's structural space
```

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

A plethora of scripts were utilized in order to acquire the subject specific image segmentations, these include scripts from within ANTs' release, and BBL internal scripts. The ants version information can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/version.txt), the ants specific binary images can be found by following the path found below on chead:

`/data/joy/BBL/applications/ANTsJLF_201603/bin`

The input provided to run JLF on chead for the PNC were the brain extracted images from the output of the ants CT pipeline.

### BBL JLF Execution Scripts
The bbl wrote various scripts in order to wrap up the execution of the joint label fusion process. These scripts were in charge of submitting the required calls to the sge grid in an efficient and parallel method. These scripts are listed below in a hierarchy, 1 being the highest level script to call. Find details of these scripts below, they can be found in the BBL repo [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/procScripts) and on the chead cluster by following the link below:  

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

The script above wraps up the steps below. An example of how to call the pipeline and explanation of the provided scripts can be found further below.:  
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

### Output

The output from the BBL's implementation of the joint label fusion piepline can be found on chead by following the path below:

`/data/joy/BBL/studies/pnc/processedData/structural/jlf/<bblid>/<datexscanid>`

Contents of subject's specific time point processing can be found below:

```shell
* **_jlfLabels.nii.gz** : The labeled image from the output of the JLF pipeline
* **_jlfIntensity.nii.gz** : The intensity image from the output of the JLF pipeline 
* **jlf10??_?_*_log.txt** : This is a text file which contains the input and output information for the registration called for each specific label set template from within the OASIS label sets
* **jlf10??_?_*_qsubLog.txt** : This is the error output from the associated ants registration call
* **jlfJLF.sh** : This is the joint label fusion command called for the specific subject
* **jlfantsJointFusionLog.txt** : This is the output for the subject's joint label fusion command call
```
## GMD

Brief: Gray matter density are the values resulting from a soft segmentation of an image. A soft segmentation is the result of segmenting an image into n tissue classes. The summation for a voxels soft tissue class across the n segmentations will equal 1. So in summary gray matter density is the confidence of the segmentation technique that the voxel belongs to the specific tissue class of interest. The segmentation program used to form GMD values within the BBL was [Atropos](https://www.ncbi.nlm.nih.gov/pubmed/21373993) which is part of ants. This was performed on the brain extracted images from the output of the ants CT pipeline, using a set post processing scripts which can be found on the repo [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/), these scripts can also be found on chead by following the link found below. Briefs of these script can also be found below, if is also important to note that a hierarchy exists in calling these scripts, 1. indicates the top level script being called. 
`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/`  


#### GMD Production Scripts

1. [submitWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/submitWrapper.sh)  
  This script should be used to create an array job for the ants CT post processing script. The required input is a cohort csv file which has three columns, bblid, scanid, and date id.  
2. [runCombineWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/runCombineWrapper.sh)  
  This script is called from within the submitWrapper.sh and should not be called individually. It requires to be called from within a sge array.  
3. [antsCTPostProcAndGMD.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh)  
  This script is used to produce the CT and GMD values. It uses the template free method for GMD production by initializsing a 3 tissue class segmentation using k means, and the refines the segmentation in two iterative segmentation using the preceding segmentation's prior maps. Details for how to call the script and input explanation can be found below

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

## Structural Module

A structural xcp module was produced although for the n1601 each of these modalities were produced using the methodology found above. The structural module was written in order to wrap up the goals of the CT, GMD, and JLF specific pipelines. The structural module can be found [here](https://github.com/PennBBL/restBold/blob/master/modules/structural/structural.mod). 