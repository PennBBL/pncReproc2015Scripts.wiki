# How Anatomical Images were Processed 

General Overview: Various metrics can be derived from the anatomical T1 mprage image. The metrics of interest for this wiki include cortical thickness, and gray matter density. Papers explaining the introduction to these methods can be found below:  

1. [Cortical Thickness](http://noodle.med.yale.edu/papers/tmicortex.pdf)  
2. [Gray Matter Density](https://www.ncbi.nlm.nih.gov/pubmed/9343609)

Each respective pipeline is expanded upon below.

## Cortical Thickness

Brief: Cortical thickness aims to find the respective voxel's distance from the white matter boundary for every cortical gray matter voxel.  This was performed on the CFN cluster for the PNC data using 
[ANTs'](https://github.com/stnava/ANTs) cortical thickness pipeline. The methods and theory behind the cortical thickness pipeline are detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/19150502). In order to perform the cortical thickness analysis, the BBL used a several scripts; these include scripts from within ants, and wrappers written specifically for BBL implementation, as well as a set of scripts to perform post processing. Find details of these scripts below.  Note that these scripts will likely be consolidated for future implementations, but the current wiki describes 

####ANTs Scripts:

All of the following ants scripts came from [ANTs version 34df70fc04dc5ba7436a267908da817fc8a12d15](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/version.txt). These scripts can be found here on the cfn cluster:

`/data/joy/BBL/applications/ants_20151007/bin/`

An explanation of these scripts can be found below. 


The ants cortical thickness pipeline involves various steps. All of these are performed within the ants [cortical thickness pipeline](https://github.com/stnava/ANTs/blob/master/Scripts/antsCorticalThickness.sh). A brief of the steps can be found below:

  1. [Bias Field Correction](https://www.ncbi.nlm.nih.gov/pubmed/20378467)  
     Bias field correction is used to adjust for any field inhomogeneities that exist during the acquisition of the subject's structural image. This is performed using ants' N4 bias field correction tool.  
 
  2. [Brain extraction](https://github.com/stnava/ANTs/blob/master/Scripts/antsBrainExtraction.sh)  
    Brain extraction is used in order to get a more accurate segmentation of the input anatomical image. Following bias field correction, images are brain extracted by registering a brain extraction template into the subject's structural space. This gives a rough extraction, the extraction is refined by performing tissue classification using ants' atropos tool, and dilating the masks from a 3-class tissue segmentation. 
  
  3. Brain n-tissue segmentation  
  A 6-class (1.Cortical GM, 2. WM, 3. Subcortical GM, 4. CSF, 5. BrainStem, 6. Cerebellum) tissue segmentation is performed in order to identify the cortical areas of the brain. This is performed by registering the template used, which in our case was the [PNC template](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation), and its respective priors. Segmentation is again performed using ants' atropos tool, using the template priors warped into subject space.  

  4. Cortical thickness  
  Cortical thickness is computed using ants' antsJointFusion  command. antsJointFusion  uses the  DiReCT (diffeomorphic registration based cortical thickness) method, which is again detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/19150502).   


### BBL Specific Ants CT Pipeline Execution Scripts
Execution of the ants cortical thickness pipeline was performed by the scripts which can be found both [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) and by following the link below on chead:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/`

Scripts below are ordered in the hierarchy in which they are called, one being the highest.

1. [antsCT_call.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCT_call.sh)  
  This script was used to wrap up the individual ants ct calls. Execution of this script can be performed by calling:

  `antsCT_call.sh </path/to/your/cohort.csv> <# of people submitting script> <your index/# of people submitting script>`  
   
  </path/to/your/cohort.csv> is a csv containing 3 columns; these columns are bblid,scanid,dateid
  <# of people submitting script> is an integer representing the total number of people the ants ct job submission will be split apart of, jobs were split across multiple analysts in order to submit a larger volume of CT pipelines in a parallel method due to chead's job submission limits.   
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
-e: This is the **non brain extracted** template image, creation is detailed [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation)  
-m: Template brain extraction mask  
-f: Template dilated brain extraction mask  
-p: Template 6 class tissue priors  
-w: Template prior weighting to use  
-t: Brain extracted template  
-o: Output file root  

### Outputs

Output for the BBL's implementation of the ants CT pipeline can be found here:

`/data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/<bblid>/<datexscanid>`

Contents of subject's specific time point processing can be found below:


```
BrainExtractionMask.nii.gz : A binary voxelwise mask indicating whether each voxel of the structural acquisition represents brain tissue.
BrainNormalizedToTemplate.nii.gz : The structural image, warped into template space.
BrainSegmentation0N4.nii.gz : A bias-field corrected version of the structural image. Why it is labelled as "segmentation" is not evident at this time.
BrainSegmentationConvergence.txt : A text file documenting iterations of the segmentation process prior to its convergence. It is unclear what this might be used for.
BrainSegmentation.nii.gz : A deterministic segmentation of the brain into tissue classes.
BrainSegmentationPosteriors1.nii.gz : A probabilistic map of cerebrospinal fluid in the subject's structural space.
BrainSegmentationPosteriors2.nii.gz : A probabilistic map of cortical grey matter in the subject's structural space.
BrainSegmentationPosteriors3.nii.gz : A probabilistic map of cerebral white matter in the subject's structural space.
BrainSegmentationPosteriors4.nii.gz : A probabilistic map of subcortical grey matter in the subject's structural space.
BrainSegmentationPosteriors5.nii.gz : A probabilistic map of the brainstem in the subject's structural space.
BrainSegmentationPosteriors6.nii.gz : A probabilistic map of the cerebellum in the subject's structural space.
BrainSegmentationTiledMosaic.png : Slices of the probabilistic segmentation overlaid on the subject's structural image.
CorticalThickness.nii.gz : The computed voxelwise cortical thickness, in the subject's structural space.
CorticalThicknessNormalizedToTemplate.nii.gz : The computed voxelwise cortical thickness, in template space.
CorticalThicknessTiledMosaic.png : Slices of the cortical thickness map overlaid on the subject's structural image.
ExtractedBrain0N4.nii.gz : The bias field-corrected image containing only brain voxels.
RegistrationTemplateBrainMask.nii.gz : A binary-valued voxelwise image indicating whether each voxel of the template corresponds to brain tissue.
sge : If this directory exists in the ANTsCT output, then it contains logs of the ANTs Cortical Thickness routine.
SubjectToTemplate0GenericAffine.mat : Affine transform from the subject's structural space into template space
SubjectToTemplate1Warp.nii.gz : Diffeomorphic warp transform from the subject's structural space into template space
SubjectToTemplateLogJacobian.nii.gz : A voxelwise measure of volume expansion or contraction when registering to the template.  Map is in template space.
TemplateToSubject0Warp.nii.gz : Diffeomorphic warp transform from template space into the subject's structural space
TemplateToSubject1GenericAffine.mat : Affine transform from template space into the subject's structural space
```

### ANTs CT Post Proc Scripts: producing voxelwise GMD, regional GMD, and regional CT values
Post-processing of the ANTsCT output was required in order to perform several tasks that are not done as part of the standard ANTsCT pipeline.   This tasks span both operations for cortical thickness and gray matter density (GMD).  

A. Cortical thickness. The post-processing script produces summary regional CT values and also creation of lower-resolution (2mm isotropic) template-space CT maps.  

B. Gray matter density.   Gray matter density are the values resulting from a soft (probabilistic) segmentation of an image. A soft segmentation is the result of segmenting an image into n tissue classes. The summation for a voxels soft tissue class across the n segmentations will equal 1. So in summary gray matter density is the confidence of the segmentation technique that the voxel belongs to the specific tissue class of interest. Here, to calculate GMD, we used [Atropos](https://www.ncbi.nlm.nih.gov/pubmed/21373993), included in ANTs. This was performed on the brain extracted images from the output of the ants CT pipeline, using a set post processing scripts which can be found on the repo [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/), these scripts can also be found on chead by following the link found below. 

These actions were performed by a hierarchy of scripts which are detailed below, 1 indicates the highest level script submitted. All of these can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) in the repo, and also by following the link on chead found below:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/`

1. [submitWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/submitWrapper.sh)  
  This script is used to submit an array job for all of the ants CT post processing jobs required to run given the input subject csv. The cohort list is a csv with 3 columns, these columns are the bblid, scanid, and the dateid. This script can be submitted by running what can be found below:  

`/bin/bash submitWrapper.sh`  

2. [runCombineWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/runCombineWrapper.sh)  
  This scripts is called from within the submitWrapper.sh script and is used to wrap up the post processing script call. It should not be called from outside of the submitWrapper.sh script. 

3. [antsCTPostProcAndGMD.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh)  
  This script is used to produce the regional CT summary values, a downsampled normalized CT image, as well as both voxelwise and regional GMD values.   It uses a template free method for GMD production by intializing a 3 tissue class segmentation using k-means clustering, and then refines the segmentation in two iterative segmentation steps using the prior maps derived from the previous segmentations. Regional summary values for GMD and CT are calculated according to the parcellation or atlas provided.  Details for how to call the script and input explanation can be found below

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


### Outputs

Images for the output of the ants CT post processing script can be found in the same location as the output of the ants CT pipeline

Contents of subject-level processing output are enumerated below:

```
atropos3class_norm.nii.gz : A normalized brain extracted and bias field corrected subject image
atropos3class_seg.nii.gz : The hard 3 class segmentation from the output of ants' Atropos command
atropos3class_prob01.nii.gz : The image's soft segmentation of the CSF area
atropos3class_prob02.nii.gz : The image's soft segmentation of the GM area
atropos3class_prob03.nii.gz : The image's soft segmentation of the WM area
atropos3class_prob02SubjToTemp.nii.gz : The image's GMD image in template space
subjectToTemplateJacobian.nii.gz : The transformation between the subject's brain extracted and bias field corrected image and the PNC template
atropos3class_prob02SubjToTempVolumeModulated.nii.gz : The output from the multiplication of the GMD image in template space and the subject to template jacobian image.
atropos3class_seg_GmMask.nii.gz : The subject's isolated GM hard segmentation
atropos3class_prob02_IsolatedGM.nii.gz : The output of the subject's GM soft segmentation multiplied the subject's hard GM segmentation
atropos3class_prob02SubjToTemp2mm.nii.gz : The subject's GM soft segmentation in down sampled template space.
```


#How to describe these procedures in methods sections of papers using PNC data

###ANTsCT

Structural image processing used tools included in ANTs (Tustison et al., 2014), .  In order to avoid registration bias and maximize sensitivity to detect regional effects that can be impacted by registration error, a custom adolescent template and tissue priors were created using data from 140 PNC participants, balanced for age and sex.  Structural images were then processed and registered to this template using the ANTs cortical thickness pipeline (Tustison et al., 2014).  This procedure includes brain extraction, N4 bias field correction (Tustison et al., 2010), Atropos tissue segmentation (Avants et al., 2011b), the top-performing SyN diffeomorphic registration method (Klein et al., 2010; Avants et al., 2011a), and direct estimation of cortical thickness estimation in volumetric space  (Das et al., 2009).  Large-scale evaluation studies have shown that this highly accurate procedure for estimating cortical thickness is more sensitive to individual differences over the lifespan than comparable techniques  (Tustison et al., 2014). 

###Grey matter density
Gray matter density was calculated using Atropos (Avants et al., 2011b), using an iterative segmentation procedure that is initialized using 3-class K-means segmentation. This procedure produces both a discrete 3-class hard segmentation as well as a probabilistic gray matter density map (soft segmentation) for each subject.

#References

Avants, B.B., Tustison, N.J., Song, G., Cook, P.A., Klein, A., and Gee, J.C. (2011a). A reproducible evaluation of ANTs similarity metric performance in brain image registration. Neuroimage 54, 2033-2044.

Avants, B.B., Tustison, N.J., Wu, J., Cook, P.A., and Gee, J.C. (2011b). An open source multivariate framework for n-tissue segmentation with evaluation on public data. Neuroinformatics 9, 381-400.

Das, S.R., Avants, B.B., Grossman, M., and Gee, J.C. (2009). Registration based cortical thickness measurement. Neuroimage 45, 867-879.

Klein, A., Ghosh, S.S., Avants, B., Yeo, B.T.T., Fischl, B., Ardekani, B., Gee, J.C., Mann, J.J., and Parsey, R.V. (2010). Evaluation of volume-based and surface-based brain image registration methods. Neuroimage 51, 214-220.

Tustison, N.J., Avants, B.B., Cook, P.A., Zheng, Y., Egan, A., Yushkevich, P.A., and Gee, J.C. (2010). N4ITK: improved N3 bias correction. IEEE Trans Med Imaging 29, 1310-1320.

Tustison, N.J., Cook, P.A., Klein, A., Song, G., Das, S.R., Duda, J.T., Kandel, B.M., van Strien, N., Stone, J.R., Gee, J.C., and Avants, B.B. (2014). Large-scale evaluation of ANTs and FreeSurfer cortical thickness measurements. Neuroimage 99, 166-179.


