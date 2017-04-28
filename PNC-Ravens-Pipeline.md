# RAVENS Pipeline

### Overview
RAVENS maps provide voxewlise estimates of volume, akin to VBM.   Maps were generated for all subjects, using some of the output from the ANTs pipeline (https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs). RAVENS maps are created using DRAMMS v1.4.  RAVENS maps are created for GM, WM, and CSF. Note that maps in the data release are unsmoothed; smoothing should be performed as appropriate for each project. 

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

Note that this processing used dramms v 1.4.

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

### Post Processing 

We resampled the Ravens GM map to 2mm isotropic space using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/resample_RavensMaps_2mm.sh)

The output of the pipeline has the suffix ` ${bblid}_${scanid}_RAVENS_2GM_2mm.nii.gz`

Furthermore, we calculated the spatial correlation between the template in subject space and the extracted brain image for QA purposes. The link to the script is [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/Output_Ravens_MeanGM_CT.sh)

# Longitudinal Processing

### Processing
The longitudinal data was processed using the pipeline described here. [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Ravens-Pipeline). We arrived to the final longitudinal sample (815 subjects) using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/generateLongitudinalSample.R). We used the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/createDlist_Ravens_N2416_201612.sh) to generate the input list of subjects that was passed to the [pipeline](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/DRAMMS_CHEAD_QEUE.sh).

### Post Processing 

We resampled the Ravens GM map to 2mm isotropic space using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/resample_RavensMaps_2mm.sh)

The output of the pipeline has the suffix ` ${bblid}_${scanid}_RAVENS_2GM_2mm.nii.gz`

Furthermore, we calculated the spatial correlation between the template in subject space and the extracted brain image for QA purposes as well as the mean GM value over cortical GM. The link to the script is [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/Output_Ravens_MeanGM_CT.sh)


# Method Section Boilerplate

In order to maximize sensitivity to detect subtle volumetric effects, advanced structural image processing and registration procedures were employed. A study-specificc template was generated from a sample of 120 PNC subjects balanced across sex, race, and age bins using the buildTemplateParallel procedure in ANTs (Avants et al., 2011a). Study-specific tissue priors were created using a multi-atlas segmentation procedure (Wang et al., 2014) to guide segmentation. Next, each subject's high-resolution structural image was processed using tools included in ANTs including brain extraction, N4 bias field correction (Tustison et al., 2010), and 3-class tissue segmentation using Atropos (Avants et al., 2011b). Voxelwise volumetric analyses used RAVENS maps (regional analysis of volumes examined in normalized space) (Davatzikos et al., 2001).  Conceptually, RAVENS maps are similar to other voxel-based morphometry methodologies but have been shown to be more accurate.  RAVENS maps were constructed using a highly accurate deformable registration with attribute matching and mutual salience weighting (DRAMMS; Ou et al., 2011).

Avants, B.B., Tustison, N.J., Song, G., Cook, P.A., Klein, A., and Gee, J.C. (2011a). A reproducible evaluation of ANTs similarity metric performance in brain image registration. Neuroimage 54, 2033-2044.

Avants, B.B., Tustison, N.J., Wu, J., Cook, P.A., and Gee, J.C. (2011b). An open source multivariate framework for n-tissue segmentation with evaluation on public data. Neuroinformatics 9, 381-400.

Davatzikos, C., Genc, A., Xu, D., and Resnick, S.M. (2001). Voxel-based morphometry using the RAVENS maps: methods and validation using simulated longitudinal atrophy. Neuroimage 14, 1361-1369.

Ou, Y., Sotiras, A., Paragios, N., and Davatzikos, C. (2011). DRAMMS: Deformable registration via attribute matching and mutual-saliency weighting. Med Image Anal 15, 622-639.

Tustison, N.J., Avants, B.B., Cook, P.A., Zheng, Y., Egan, A., Yushkevich, P.A., and Gee, J.C. (2010). N4ITK: improved N3 bias correction. IEEE Trans Med Imaging 29, 1310-1320.

Wang, H., Cao, Y., Syeda-mahmood, T., 2014. Multi-atlas segmentation with learning-based label fusion. Machine Learning in Medical Imaging 35, 256-263.

