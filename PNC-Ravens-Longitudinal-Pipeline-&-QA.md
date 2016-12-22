# RAVENS Pipeline

### Background 
From CBICA: "RAVENS maps are tissue density maps. They are always defined in the target image space. The RAVENS value at a voxel encodes how many times of volume has been deformed from the source image to the target image at this voxel. In other words, the RAVENS value records volumetric change ratio" [CBICA](https://www.cbica.upenn.edu/sbia/software/dramms/tools/ravens.html)

### Processing
The longitudinal data was processed using the pipeline described here. [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Ravens-Pipeline). We arrived to the final longitudinal sample (815 subjects) using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/generateLongitudinalSample.R). We used the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/createDlist_Ravens_N2416_201612.sh) to generate the input list of subjects that was passed to the [pipeline](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/DRAMMS_CHEAD_QEUE.sh).

###Post Processing 

We resampled the Ravens GM map to 2mm isotropic space using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/resample_RavensMaps_2mm.sh)

The output of the pipeline has the suffix ` ${bblid}_${scanid}_RAVENS_2GM_2mm.nii.gz`

Furthermore, we calculated the spatial correlation between the template in subject space and the extracted brain image for QA purposes as well as the mean GM value over cortical GM. The link to the script is [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/Output_Ravens_MeanGM_CT.sh)

###QA Process

We flagged 61 subjects using the thresholds generated from the 1601 based on two categories:

1. They were excluded due to being outliers in spatial correlation between template inn subject space and extracted brain image as defined by 2.5 SD below the mean (48 subjects, Thresholds: mean=0.9787415, SD=0.006017818)
2. They were excluded due to being outliers in mean GM over GM CT as 2.5 SD away from the mean (26 subjects, Thresholds: mean=766.0938, SD=100.0331).

As an additional post-processing step. We inspected the 5 images flagged using the mean GM measure and the 10 images with the lowest spatial correlation. While there were some extracted brains that were bad, there were all flagged under the T1QA pipeline, and thus no additional exclusions were necessary.

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/n1601_GenerateQA_Ravens_meanCT.R) used to do this. 

This is the path to the output QA: `/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/t1struct/ravens/n815_Ravens_QA.csv`
