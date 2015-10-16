
**1) Select template subject sample:**

/data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/template//selectTemplateSampleV2.R

Associated markdown file is here (executed locally rather than on cluster)

/data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/template//selectTemplateSampleV2.Rmd

PDF output w/ sanity checking is here:

/data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/template//selectTemplateSampleV2.pdf

Subject lists and demo data for 120 subjects are here:

/data/jag/BBL/projects/pncReproc2015/template/subjectLists

Symlinked images to be used for template are here:

/data/jag/BBL/projects/pncReproc2015/template/images/

**2) Creating an initial template with buildTemplateParallel**

Initially ran this without a target, rigid + affine only

//data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/initialTemplate1Btp.sh

Output here:

/data/jag/BBL/projects/pncReproc2015/template/initialTemplate1

Second iteration using that as a target, default parameters.  Note that I *should* have padded this initial template before proceeding.

//data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/initialTemplate2Btp.sh

Output here:

/data/jag/BBL/projects/pncReproc2015/template/initialTemplate2/

**3) Creating final template with antsJointFusion**

in this step, take the (already very nice) average image created by antsBuildTemplate parallel and perform joint intensity fusion to make it even sharper.  This is slow.  The "target" image here is the second iteration of the btp template.  The "input" or "atlas" images are the warped to template (i.e. "deformedt1") images.   

Also, before doing joint intensity fusion, we need to normalize and pad the images (this is done with imageMath).  One script does all of this:

/data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/jifTemplate.sh

Note that antsJointFusion is a bit tempermental and requires a "-g" flag prior to each of the "atlas images"; so input becomes "-g $subj_deformedt1_normalized_padded.nii.gz" for each one.   To handle that, as part of the above script, I write out an intermediate bash script that calls joint intensity fusion, which is submitted to qsub. 

/data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/template/callJif.sh

Look at the scripts for details. Note that you need to set a higher memory limit on qsub than default for this step; here I used 20G to be really safe.




