# RAVENS Pipeline

### Background 
From CBICA: "RAVENS maps are tissue density maps. They are always defined in the target image space. The RAVENS value at a voxel encodes how many times of volume has been deformed from the source image to the target image at this voxel. In other words, the RAVENS value records volumetric change ratio" [CBICA](https://www.cbica.upenn.edu/sbia/software/dramms/tools/ravens.html)

### Processing
The longitudinal data was processed using the pipeline described here. [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Ravens-Pipeline). We arrived to the final longitudinal sample (815 subjects) using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/generateLongitudinalSample.R). We used the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/createDlist_Ravens_N2416_201612.sh) to generate the input list of subjects that was passed to the [pipeline](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/DRAMMS_CHEAD_QEUE.sh).

###Post Processing 

We resampled the Ravens GM map to 2mm isotropic space using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/resample_RavensMaps_2mm.sh)

The output of the pipeline has the suffix ` ${bblid}_${scanid}_RAVENS_2GM_2mm.nii.gz`

Furthermore, we calculated the spatial correlation between the template in subject space and the extracted brain image for QA purposes as well as the mean GM value over cortical GM. The link to the script is [here](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/Output_Ravens_MeanGM_CT.sh)
