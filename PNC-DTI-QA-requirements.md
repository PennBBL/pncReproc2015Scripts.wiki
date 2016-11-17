## **DTI QA File and Column names**

**File location and description**

This file has information on DTI processing that has been completed on CFN in 32 and 64 directions for the 1601 GO1 sample. 

It can be found:
    `/data/joy/BBL/projects/pncReproc/DTI_QA/DTI_QA_10_22.csv`

And the associated README is also found: 
    `/data/joy/BBL/projects/pncReproc/DTI_QA/DTI_QA_10_22.csv` 

There are 36 variables, each of which is listed below with a brief description in the order that it appears in the .csv

## Explanation of variables

**For binary columns: 1=yes, 0=no**

1. BBLID
1. Scanid
1. Tr35: TR value for the 35 direction DTI sequence
1. Tr36: TR value for the 36 direction DTI sequence
1. raw_35: binary column if a subject has raw 35 direction data on CFN
1. raw_36: binary column if a subject has raw 36 direction data on CFN
1. DTI_ManualQA_Score_32: Manual QA score for DTI in 32 directions, 0=bad, 1=acceptable, 3=good
1. final_32: binary column for if a subject has been processed in 32 directions
1. DTI_ManualQA_Score_64: Manual QA score for DTI in 64 directions, 0=bad, 1=acceptable, 3=good
1. final_64: binary column for if a subject has been processed in 64 directions
1. b0: binary column is a subject has a usable b0 image
1. dico: binary column if a subject has been dico corrected using the b0 image
1. bedpost: binary column if a subject has been processed through bedpost
1. dti2xcp: binary column if a subject has been processed through XCP with B0 applied
1. baumDti: binary column if a subject has been processed through Graham’s DTI processing
1. include_32: binary as to include/exclude criteria for 32 directions based on b0, TSNR, manual QA
1. include_64: binary as to include/exclude criteria for 64 directions based on b0, TSNR, manual QA
1. clipcount_32
1. tsnr_32
1. maxiumum_intensity_outlier_32
1. mean_intensity_outlier_32
1. rel_mean_rms_motion_32
1. tsnr_flag_32: binary indicating tsnr<7.14
1. meanREL_flag_32: binary indicating meanREL>0.503
1. outmean_flag_32: binary indicating outmean>1068
1. outmax_flag_32: binary indicating outmax>3847
1. clipcount_64
1. tsnr_64
1. maxiumum_intensity_outlier_64
1. mean_intensity_outlier_64
1. rel_mean_rms_motion_64
1. tsnr_flag_64: binary indicating tsnr<6.47
1. meanREL_flag_64: binary indicating meanREL>0.82
1. outmean_flag_64: binary indicating outmean>866.9
1. outmax_flag_64: binary indicating outmax>7041
1. Notes