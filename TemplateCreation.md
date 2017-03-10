**NOTE:** Due to CFN directory re-org, around thanksgiving 2015 we moved from /data/jag/BBL to /data/joy/BBL. I have written this wiki according the the *current* directory structure ("joy"); however, all scripts reference /data/jag as that is the tree they were executed under.

**FINAL OUTPUT IS HERE**
Template images: /data/joy/BBL/projects/pncReproc2015/template/pncTemplate_20151029/

Normalized priors: /data/joy/BBL/projects/pncReproc2015/template/pncTemplate_20151029/priorsNormFinal


**1) Select template subject sample:**

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template//selectTemplateSampleV2.R

Associated markdown file is here (executed locally rather than on cluster)

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template//selectTemplateSampleV2.Rmd

PDF output w/ sanity checking is here:

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template//selectTemplateSampleV2.pdf

Subject lists and demo data for 120 subjects are here:

/data/joy/BBL/projects/pncReproc2015/template/subjectLists

Symlinked images to be used for template are here:

/data/joy/BBL/projects/pncReproc2015/template/images/  

[note that these are symlinked to old /jag structure so probably now are broken]


**2) Creating an initial template with buildTemplateParallel**

Initially ran this without a target, rigid + affine only

//data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/initialTemplate1Btp.sh

Output here:

/data/joy/BBL/projects/pncReproc2015/template/initialTemplate1

Second iteration using that as a target, default parameters.  [Note that I *should* have padded this initial template before proceeding. But I did not; did that later.]

//data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/initialTemplate2Btp.sh

Output here:

/data/joy/BBL/projects/pncReproc2015/template/initialTemplate2/


**3) Creating final template with antsJointFusion**

in this step, take the (already very nice) average image created by antsBuildTemplate parallel and perform joint intensity fusion to make it more even in intensities.  This is slow.  The "target" image here is the second iteration of the btp template.  The "input" or "atlas" images are the warped to template (i.e. "deformedt1") images.   

Also, before doing joint intensity fusion, we need to normalize and pad the images (this is done with imageMath).  One script does all of this:

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/jifTemplate.sh

Note that antsJointFusion is a bit tempermental and requires a "-g" flag prior to each of the "atlas images"; so input becomes "-g $subj_deformedt1_normalized_padded.nii.gz" for each one.   To handle that, as part of the above script, I write out an intermediate bash script that calls joint intensity fusion, which is submitted to qsub. 

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/callJif.sh

Look at the scripts for details. Note that you need to set a higher memory limit on qsub than default for this step; here I used 20G to be really safe.

The output used to be here-- /data/joy/BBL/projects/pncReproc2015/template/jifTemplate/jifTemplate_20151021.nii.gz.


**4) JLF using OASIS IMAGES TO MAKE PRIORS**

Next step is to make priors; this is done in several stages. 

*A) Joint Label Fusion*

Next we segmented the JIF template with ants joint label fusion using the OASIS labels.  Script is here:

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/jointLabelFusionOasis.sh

Note that the "target" is the whole-head image from JIF made above.  The labeled images are the whole-head labeled oasis images

/data/jet/grosspeople/Volumetric/SIEMENS/pipedream2014/antsMalf/data/OASIS30/Heads

The output of JLF is here:

/data/joy/BBL/projects/pncReproc2015/template/jlfOasis/

Note however, that the JLF wrapper (i..e, antsJointLabelFusion.sh) in the end calls antsJointFusion (JIF) and failed due to a bug.  Thus I had to call it manually at the last step.  


/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/jointIntensityFusionOasis.sh

Note that this script, like the JIF call for the template, makes an intermediate "command" file that gets submitted to the grid:

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/callJifOasis.sh

Thus the segmented image and posteriors get made and are here:

/data/joy/BBL/projects/pncReproc2015/template/jlfOasis/jlfLabels.nii.gz
/data/joy/BBL/projects/pncReproc2015/template/jlfOasis/jlf_Posteriors*

*B) Make priors*

Next step is to take the segmeneted image from JLF, and smooth it using a 1mm kernel

Also, the CSF that comes out of that segmentation is not great (doesn't include extra-parenchymal CSF) so we get another CSF prior using Atropos on the brain-extracted template image.

Script that does all this is here:

//data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/makePriors.sh

As part of this script I also copied over the template images into this "final" directory

/data/joy/BBL/projects/pncReproc2015/template/pncTemplate_20151029

Note that originally the UNNORMALIZED priors (prior1.nii.gz, prior2.nii.gz, etc) lived in this directory, as did the atropos output (in "kmeans") but I later moved them here to reduce confusion.

/data/joy/BBL/projects/pncReproc2015/template/priorsNoNorm/
/data/joy/BBL/projects/pncReproc2015/template/kmeans/

*C) Normalize priors*

As the CSF prior came from k-means, and the others were smoothed JLF segmentations, need to normalize them so the priors add up to 1 at every voxel

Script to normalize priors is here:

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/renormPriorsWrapper.R

This script is a wrapper that passes parameters to a generalised underlying script (written by the ANTslords) that does the work of renormalising Atropos and JLF priors so that they sum to 1 within the template brain mask:

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/renormalizePriorsPreserveCSF.R

Final normalized priors are here:

/data/joy/BBL/projects/pncReproc2015/template/pncTemplate_20151029/priorsNormFinal

NOTE: prior_001-prior_006 are different tissue classes: 1 = csf; 2 = Cortical GM; 3 = Cortical WM; 4 = DGM; 5 = brain stem; 6 = cerebellum