## **DTI QA File and Column names**

**File location and description**

This file has information on DTI processing that has been completed on CFN in 32 and 64 directions for the 1601 GO1 sample. 

It can be found:
    `/data/joy/BBL/projects/pncReproc/DTI_QA/DTI_QA_10_22.csv`

And the associated README is also found: 
    `/data/joy/BBL/projects/pncReproc/DTI_QA/DTI_QA_10_22.csv` 

## Explanation of variables

**For binary columns: 1=yes, 0=no**

1. Column 1: BBLID
1. Column 2: Scanid
Tr35: TR value for the 35 direction DTI sequence

Tr36: TR value for the 36 direction DTI sequence

raw_35: binary column if a subject has raw 35 direction data on CFN

raw_36: binary column if a subject has raw 36 direction data on CFN

DTI_ManualQA_Score_32: Manual QA score for DTI in 32 directions, 0=bad, 1=acceptable, 3=good

final_32: binary column for if a subject has been processed in 32 directions

DTI_ManualQA_Score_64: Manual QA score for DTI in 64 directions, 0=bad, 1=acceptable, 3=good

final_64: binary column for if a subject has been processed in 64 directions

b0: binary column is a subject has a usable b0 image

dico: binary column if a subject has been dico corrected using the b0 image

bedpost: binary column if a subject has been processed through bedpost

dti2xcp: binary column if a subject has been processed through XCP with B0 applied

baumDti: binary column if a subject has been processed through Graham’s DTI processing

include_64: binary as to include/exclude criteria for 64 directions based on b0, TSNR, manual QA

include_wT1ex_64: binary as to include/exclude criteria for 64 directions based on b0, TSNR, manual QA, T1

include_32: binary as to include/exclude criteria for 32 directions based on b0, TSNR, manual QA

include_wT1ex_32: binary as to include/exclude criteria for 32 directions based on b0, TSNR, manual QA, T1

tsnr_flag_32: binary indicating tsnr<7.14

meanREL_flag_32: binary indicating meanREL>0.503

outmean_flag_32: binary indicating outmean>1068

outmax_flag_32: binary indicating outmax>3847

tsnr_flag_64: binary indicating tsnr<6.47

meanREL_flag_64: binary indicating meanREL>0.82

outmean_flag_64: binary indicating outmean>866.9

outmax_flag_64: binary indicating outmax>7041
