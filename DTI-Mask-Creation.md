The following describes the creation of a DTI coverage mask and the script used. 

Mask creation requires the use of a bash script and an R script. 

Bash script located: `/data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/combineMasks.sh`

R script located: `/home/prupert/pncReproc2015Scripts/DTI_QA/coverageMask_DTI.R`


**Description of Bash and R scripts**

The bash script takes in a .csv with a list of bblid_scandatexscanid. This script is based off of Adon's paces QA combineImages.sh and merges all dti2xcp_maskSTD.nii.gz for each subject into one mask. 

`combineMasks.sh {input CSV} {output .nii.gz location}`

The R script requires x,y,z coordinates to be entered. It will then find masks that do not have data at those points and will remove them to improve the coverage mask. 

## Initial Mask Creation

An initial mask was created using the n1601 list of all GO1 subjects. This resulted in a coverage mask where n=1375. Using the bash script, the creation of this mask took an input of a list of the n1601 subjects and used their dti2xcp mask. 

Mask is located: `/data/joy/BBL/projects/pncReproc2015/DTI_QA/n1601_subjects_order_mul.nii.gz`

## Iteration 1

To improve coverage, a new mask was created by finding coordinates in the n1601_subjects_order_mul.nii.gz mask. The coordinates used were: (32,31,32), (32,52,67), (62,92,59). 

The coverageMask_DTI.R script took in the initial mask and mask lists to find bblids where coverage was missing from the coordinates above. A new list was created of n=1139. 

Mask is located: `/data/joy/BBL/projects/pncReproc2015/DTI_QA/iteration1_mul.nii.gz






  