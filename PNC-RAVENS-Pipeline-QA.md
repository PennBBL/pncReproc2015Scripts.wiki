# Overview

This wiki goes over the quality assurance pipeline for the RAVENS images. There are two different pipelines, the cross-sectional and longitudinal ones. We first ran the quality assurance pipeline on the cross-sectional data and applied the parameters acquired (means and SDs of QA metrics) to the longitudinal dataset. This QA pipeline was done separately from the structural QA pipeline. However, we found no further images that were flagged through this RAVENS QA pipeline. Therefore, if using RAVENS images, the correct QA metric is the t1Exclude variable in the t1QaData folder. More info on the structural QA pipeline [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-ANTs-Processing-N2416-QA-Results).

# QA Process

We flagged 58 subjects based on two categories:

1. They were excluded due to being outliers in spatial correlation between template in subject space and extracted brain image as defined by 2.5 SD below the mean (50 subjects)
2. They were excluded due to being outliers in RAVENS averaged over all voxels in the grey matter prior (>2.5 SD away from the group mean) (10 subjects)

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n1601_GenerateQA_Ravens_meanCT.R) used to do this. 

This is the path to the output QA: `/data/joy/BBL/studies/pnc/n1601_dataFreeze//neuroimaging/t1struct/ravens/n1601_Ravens_QA_2017March28.csv`

As an additional post-processing step, we inspected the 10 images flagged using the mean GM measure and the 3 images with a spatial correlation lower than 0.95. While there were some extracted brains that were bad, there were all flagged under the T1QA pipeline. Therefore, we use the T1QA pipeline to QA ravens maps alone, and no added flags are needed. 

The post-processing code is located in this [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n1601_GenerateQA_Ravens_meanCT.R) used to do this. 

# Longitudinal QA Process
### QA Process

We flagged 114 subjects out of the 2416 using the thresholds generated from the 1601 based on two categories:

1. They were excluded due to being outliers in spatial correlation between template inn subject space and extracted brain image as defined by 2.5 SD below the mean (85 subjects, Thresholds: mean=0.9787415, SD=0.006017818)
2. They were excluded due to being outliers in mean GM over GM CT as 2.5 SD away from the mean (31 subjects, Thresholds: mean=766.0938, SD=100.0331).

As an additional post-processing step. We inspected the 10 images flagged using the mean GM measure and the 5 images with a spatial correlation less than 0.95. While there were some extracted brains that were bad, there were all flagged under the T1QA pipeline, and thus no additional exclusions were necessary.Therefore, we use the T1QA pipeline to QA ravens maps alone, and no added flags are needed. 

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n2416/n1601_GenerateQA_Ravens_meanCT.R) used to do this. 

This is the path to the output QA: 
`/data/joy/BBL/studies/pnc/n2416_dataFreeze//neuroimaging/t1struct/ravens/n2416_Ravens_Qa_2017March28.csv`

# Regression Testing

We tested the pipeline in two different ways, we used two different accounts (Megan Quarmley and Angel Garcia de la Garza) to recreate the same results for a sample of 10 subjects. Furthermore, Angel Garcia de la Garza reran the pipeline 3 times for a sample of 5 subjects to ensure that it is replicable. 

## Assessment of reproducibility (2)

In order to evaluate processing reproducibility, the RAVENS analysis was replicated for a subsample of 20 subjects, at least 10 of which were selected from the longitudinal sample. The cohort list for replication is detailed below:

```
/data/joy/BBL/projects/pncReproc2015/ravens/replication/cohort.csv
```

Replication was assessed by a simple command-line comparison of voxelwise pipeline outputs, which was sufficient to establish identity between the original and reproduced data. The code for this assessment is printed below.

```
pushd /data/joy/BBL/studies/pnc/processedData/structural/ravensReplica/
subj=$(ls -d */*)
for s in $subj
   do
   echo ${s}
   for i in $(seq 3)
      do
      fslcc \
      /data/joy/BBL/studies/pnc/processedData/structural/ravensReplica/${s}/*RAVENS_${i}.nii* \
      /data/joy/BBL/studies/pnc/processedData/structural/ravensSBIA/${s}/*RAVENS_${i}.nii*
   done
done
popd
```