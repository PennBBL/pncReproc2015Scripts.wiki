# RAVENS Pipeline

### Background 
From CBICA: "RAVENS maps are tissue density maps. They are always defined in the target image space. The RAVENS value at a voxel encodes how many times of volume has been deformed from the source image to the target image at this voxel. In other words, the RAVENS value records volumetric change ratio" [CBICA](https://www.cbica.upenn.edu/sbia/software/dramms/tools/ravens.html)

### Input
In order to generate our RAVENS maps we used the following:

1. PNC Template in 1mm
2. ExtractedBrain0N4.nii.gz : The bias field-corrected image containing only brain voxels. [From ANTS Output](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs#outputs)
3. atropos3class_seg.nii.gz : The hard 3 class segmentation from the output of ants' Atropos command [From ANTS Output] (https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs#outputs-1)

### Scripts 

The script to generate the RAVENS maps has the following inputs and submits individual DRAMMS jobs to the queue. 

Inputs:

1. List of bblids and scanids
2. Path to the output log directory
3. Root input path
4. Root output path

Subject level call is here:

    sublist=/data/joy/BBL/projects/pncReproc2015/ravens/N1601_Ravens_bblidScanid_201610.csv
    logpath=/data/joy/BBL/projects/pncReproc2015/ravens/logs 
    inpath=/data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/
    outpath=/data/joy/BBL/studies/pnc/processedData/structural/ravens/
    /data/joy/BBL/projects/pncReproc2015/ravens/DRAMMS_CHEAD_QEUE.sh $sublist $logpath $inpath $outpath


Each individual DRAMMS calls looks like this:

    /data/joy/BBL/applications/dramms/bin/dramms -S $mprage -T $pncTemplate -D $defName -R $ravens -l 1,2,3 -L $segname

For the following call each variable is defined as:

+ $mprage : Points to our subject specific extracted brain
+ $pncTemplate: Points to the PNC template
+ $defName: Output name for the deformation field
+ $ravens: output name for the ravens maps
+ $segname: atropos 3-class segmentation

The script to generate the RAVENS maps can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/DRAMMS_CHEAD_QEUE.sh)

### Output 

The pipeline outputs generates the following:

Tissue specific RAVENS Maps:
+ `${bblid}_${scanid}_RAVENS_1.nii.gz` (CSF specific RAVENS Map)
+  `${bblid}_${scanid}_RAVENS_2.nii.gz` (GM specific RAVENS Map)
+  `${bblid}_${scanid}_RAVENS_3.nii.gz` (WM specific RAVENS Map)

Deformation Field from template to subject space: `${bblid}_${scanid}_deformation_field.nii.gz` 

Template in subject space: `${bblid}_${scanid}_templateInSubjectSpace.nii.gz`

Mean GM values on cortical GM prior thresholded at 0.1: `${bblid}_${scanid}_MeanGM_CT_RAVENS2.txt`

Example output path here: `/data/joy/BBL/studies/pnc/processedData/structural/ravens/${bblid}/${scanid}/

###Post Processing 

We resampled the Ravens GM map to 2mm isotropic space using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/resample_RavensMaps_2mm.sh)

The output of the pipeline has the suffix ` ${bblid}_${scanid}_RAVENS_2GM_2mm.nii.gz`

Furthermore, we calculated the spatial correlation between the template in subject space and the extracted brain image for QA purposes. The link to the script is [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/Output_Ravens_MeanGM_CT.sh)

###QA Process

We flagged 58 subjects based on two categories:

1. They were excluded due to being outliers in spatial correlation between template inn subject space and extracted brain image as defined by 2.5 SD below the mean (50 subjects)
2. They were excluded due to being outliers in mean GM over GM CT as 2.5 SD away from the mean (10 subjects)

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n1601_GenerateQA_Ravens_meanCT.R) used to do this. 

This is the path to the output QA: `/data/joy/BBL/projects/pncReproc2015/ravens/N1601_Ravens_QA.csv`

TS notes
Would make QA it's own page
Spatial corr:Would look at outliers on spatial correlation, and then a couple of non-outlier lower tail-- make sure those are ok, and if so, stop
For ravens values: would see how many of these are alerady removed by "T1_exclude" flag-- prob most.  If not removed alreday, would look at ravens map and see if it is crazy; if not crazy, then ok.
--> hopefully this means you only have to look at 5-20 images.