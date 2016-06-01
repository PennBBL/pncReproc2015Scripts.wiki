___Champs: this looks great.  A couple minor pieces of feedback:_

_1) Would make output as code block_

_2) Would crate an integrated script that also renames output to prepend ID and execute the post-processing of priors.  Can be done on an ad-hoc basis for current ouput (don't rerun!!!) but will be used for final PNC subjects this month and reward / other datasets/_

_3) Would add a bit on thought process for flags to ANTsCT -- reference discussions with @pacook_

_4) Would have a final section that desecribes other scripts in ANTsCT folder in repo-- if not needed / old would put in an "old" subfolder or remove._

_5) Would make sure reference intermediate scripts like ANTsCT_SGE etc_



All T1 acquisitions were processed using the ANTs Cortical Thickness routine, included in the ANTs base as antsCorticalThickness.sh .

### Pipeline

The ANTsCT pipeline consists of the following stages:
* Identification and extraction of voxels corresponding to brain tissue
* N4 bias field correction (0N4)
* Segmentation of the extracted, bias-corrected brain into tissue classes based on anatomical priors
* Determination of voxelwise cortical thickness based on the grey-matter anatomical posterior
* Computation of transforms (diffeomorphic warp and affine) between the subject's anatomical space and a specified template space
* Normalisation of the structural image and the cortical thickness map into the template space  
* Calculation of GMD and CT values

### Outputs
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
* **brainvols.csv** : No idea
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
### Scripts
The ANTsCT routine was performed via a call from a wrapper that iterated through all subjects. For the PNC dataset, this wrapper is located at:

`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/antsCT_call.sh`

The specifications of the call were as follows. Input was primarily generated as described in the template creation documentation.

```shell
/data/jag/BBL/applications/ants_20151007/bin/antsCorticalThickness.sh \
    -d 3 \
    -a ${input} \
    -e /data/jag/BBL/projects/pncReproc2015/template/pncTemplate_20151029/template.nii.gz \
    -m /data/jag/BBL/projects/pncReproc2015/template/pncTemplate_20151029/templateMask.nii.gz \
    -f /data/jag/BBL/projects/pncReproc2015/template/pncTemplate_20151029/templateMaskDil.nii.gz \
    -p /data/jag/BBL/projects/pncReproc2015/template/priors/renorm/prior_00%d.nii.gz \
    -w 0.2 \
    -t /data/jag/BBL/projects/pncReproc2015/template/pncTemplate_20151029/templateBrain.nii.gz \
    -o /data/jag/BBL/projects/pncReproc2015/antsCT/${bblid}/${dovisit}x${scanid}/
```


#### GMD and CT post processing steps were performed by:  


`/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/combinePriors2-4-5.sh` which was called from within a sge job array submission script the two associated scripts for his process are:  
  1.)/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/submitWrapper.sh  
* This script creates the job submission array 
  2.)/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/runCombineWrapper.sh  
* This script submits each job individually   


```shell
/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/antsCT/combinePriors2-4-5.sh \ 
    -d  /path/To/AntsCT/output/Directory/  \
    -o  /outputImageName.nii.gz  \
    -p  /path/to/parcellationMask.nii.gz \   
    -P  parcOutputDir \  
    -t /path/to/image/to/qa/with.nii.gz  \  
    -D /optional/path/to/roi/index/file.1D
```