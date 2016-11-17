**This page gives an overview of the DTI pipeline.**

The diffusion analysis includes two scripts: 

1. GO1_DTI_pipeline.sh.
1. GO1_DTI_process.sh.

* The scripts are designed to work on CFN Cluster on PNC data. 
* Data is processed for both 32 and 64 direction sets. 
* Folder structure and steps are mirrored for both direction sets. 

# **GO1_DTI_pipeline.sh**

* Inputs for the DTI_pipeline script are raw images.
* Output will be converted and concatenated NIFTI file (.nii). QA metric text file(s) will be created. 

**Getting set up:**

* Input to this script is a .csv file that includes IDs (bblid_scanidxdate) for subjects that need to be processed.

**Creating output directories:**

* Separate output directories are created for 32 and 64 direction data. The 32 direction processing uses the first DWI  series collected ('35 series'). The 64 direction processing merges the 35 and 36 series together (for a total of 71 total images). 

_Note: the b=0 images are interspersed throughout each of the scans. There are seven total, three of which are included in the 35 series and four are included in the 36 series._

**Creating images to be processed**:

* This script creates NIFTI images, direction (bvecs) and weighting (bvals) text files. The process differs for 32 and 64 direction sets.

**64 directions**

* sequence2nifti.sh is used with the DTI_CONCAT flag. This subscript merges the two DWI series, including the bvecs and bvals text files:  
  
  `/home/melliott/scripts/sequence2nifti.sh DTI_CONCAT $output $raw_35 $raw_36`

**32 directions**
* Standard mricron ([Chris Rorden](http://www.cabiatl.com/mricro/mricron/dcm2nii.html)) conversion is used with the following calls:

  `/share/apps/mricron/ver_2015_06_01/dcm2nii -g N -p N -d N -e N -i N -v Y -f Y -r N -o $output_folder $raw_35_dicoms` 

* All files are then converted to .nii.gz using the following command: **??What is meant by all?? All 32 or All 32 and 64**
  
  `/share/apps/fsl/5.0.8/bin/fslchfiletype NIFTI_GZ $raw_dicoms`

**Quality Assurance (QA)**

* Details on theh QA procedure can be found in [Roalf et al., 2016](https://www.ncbi.nlm.nih.gov/pubmed/26520775)
 
* Input to the QA script is the NIFTI (.nii.gz) file generated above and the associated bvals and bvecs.
  
  `/home/melliott/scripts/qa_dti_v2.sh -keep $.nii.gz $bval $bvec $output_qa_file`

* Upon completion of QA, the subject ID is added to joblist that will be the input for the process script. 
  
  `qsub -V -q all.q -S /bin/bash -j y -t 1-${ntasks} /data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/GO1_DTI_process.sh $joblist`

**The processes of this script are now complete.**

# **GO1_DTI_process.sh**

Final output of the DTI_process script is dtifit. 

**Step 1**
Create a DTI coverage mask for each subject by back transforming FSL's FMRIB58 DTI mask to native space (registers a single b=0 dwi image to FMRIB58 DTI FA map) 

flirt -dof6 -in qa/*b0mean.nii.gz -ref FMRIB58_FA_1mm.nii.gz -out $id_dwi_n_standard_space.nii.gz -omat $id_dwi_n_standardspace.mat

**Step 2**
Invert transform

convert_xfm -omat $id_std_n_dwi_space.mat -inverse $id_dwi_n_standard_space.mat

**Step 3**
Transform FMRIB58 FA to single subject space

flir -in $FMRIB58_mask.nii.gz -ref qa/*b0_mean.nii.gz -inter nearestneighbour -applyxfm -init $id_std_n_dwi_space.mat -out $id_dtistd_2_mask.nii.gz 

**Step 4**
Run FSL EDDY for motion correction and eddy current correction 

eddy --imain=$merged_64_direction_dit --mas=$id_dtistd_2_mask.nii.gz --acqp=$acqparams --index=$indexfile --bvecs=$bvecs --bvals=$bvals --out=eddy/$id_eddy

**Step 5**
Extract Motion Parameters from EDDY Corrected data

**Step 6**
Rotate bvecs

/home/melliott/scripts/ME_rotate_bvecs.sh $bvecs $output_bvecs $id_eddy_eddy_parameters

**Step 7**
Apply distortion correction 

- requires b0map data: *mag1_brain.nii, *rpsmapnii, *mask.nii
- uses first dicom of the 35 direction data to apply the distortion correction 

**Step 8**
Estimate tensor with confound regressors and with rotated b-vectors file distortion correction 

- requires distortion corrected image, dtistd_2_mask, rotated bvecs, ovals, and eddy motion parameters 
- output is dtifit 

**Step 9**
Pull QA data

-will print: clip count, tsnr, gmean, outmax, outmean, outcount, meanABSrms, menRELrms, maxABSrms, maxRELrms

Final data lives: /data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$subid/DTI_64/dtifit