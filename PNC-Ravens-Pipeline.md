# RAVENS Pipeline

### Background 
From CBICA: "RAVENS maps are tissue density maps. They are always defined in the target image space. The RAVENS value at a voxel encodes how many times of volume has been deformed from the source image to the target image at this voxel. In other words, the RAVENS value records volumetric change ratio" `https://www.cbica.upenn.edu/sbia/software/dramms/tools/ravens.html`

### Input
In order to generate our RAVENS maps we used the following:

1. PNC Template in 1mm
2. ExtractedBrain0N4.nii.gz : The bias field-corrected image containing only brain voxels. (From `https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs#outputs`)
3. atropos3class_seg.nii.gz : The hard 3 class segmentation from the output of ants' Atropos command (From `https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs#outputs-1`)

### Scripts 

The script to generate the RAVENS maps accepts a list of bblids and scanids and submits individual DRAMMS jobs to the qeue. Each individual DRAMMS calls looks like this:

/data/joy/BBL/applications/dramms/bin/dramms -S $mprage -T $pncTemplate -D $defName -R $ravens -l 1,2,3 -L $segname

For the following call each variable is defined as:

+ $mprage : Points as our subject specific extracted brain
+ $pncTemplate: Points to the PNC template
+ $defName: Output name for the deformation field
+ $ravens: output name for the ravens maps
+ $segname: atropos 3-class segmentation

The script to generate the RAVENS maps can be found here: `https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/DRAMMS_CHEAD_QEUE.sh`



### Output 
QA Process