# Preprocessing of diffusion weighted imaging data in the PNC

**General Overview of DTI acquistion:** Diffusion weighted imaging (DWI) scans were obtained using a twice-refocused spin-echo (TRSE) single-shot EPI sequence (TR=8100 msec, TE=82 mesc, FOV=240mm2/240mm2; Matrix= RL: 128/AP:128/Slices:70, in-plane resolution (x & y) 1.875mm2; slice thickness=2 mm, gap=0; FlipAngle=90o/180 o /180o, volumes=71, GRAPPA factor =3, bandwidth=2170 Hz/pixel, PE direction=AP). The sequence employs a four-lobed diffusion encoding gradient scheme combined with a 90-180-180 spin-echo sequence designed to minimize eddy-current artifacts (Reese et al., 2003). Two separate 32 direction acquisition sequences were acquired. The first (dti35) included 32 b = 1000 s/mm2 and 3 b=0 images, the second (dti36) included b = 1000 s/mm2 and 4 b=0 images. Thus, when the two sequences are combined this results in a 64 diffusion-weighted directions with b = 1000 s/mm2 and 7 interspersed scans where b = 0 s/mm2. Total Scan time was approximately 11 minutes. The imaging volume was prescribed in axial orientation covering the entire cerebrum with the topmost slice just superior to the apex of the brain. Diffusion Tensor Imaging (DTI) preprocessing included the use of the field map sequence (B0). Peer-reviewed reference for these procedures is included in [Roalf et al., (2016).](https://www.ncbi.nlm.nih.gov/pubmed/26520775)

**General Overview of DTI image processing:** Briefly, DTI data were merged into a single series (64 direction processing) and QA procedures were run. The skull was removed by generating a brain mask for each subject by registering a binary mask of a standard image (FMRIB58_FA) to each subject’s brain using FLIRT (Smith, 2002). When necessary, manual adjustments were made to this mask. Next, eddy currents and movement were estimated and corrected using FSL’s eddy tool (Woolrich et al., 2001).  This tool simultaneously models the effects of diffusion eddy current and head movement on DTI images in order to reduce the amount of resampling. The intended use for eddy is with high-direction, high b-value data that encompass the whole sphere, but it can be used for more common DTI data.  Next, the diffusion gradient vectors were rotated to adjust for motion using the 6-parameter motion output generated from eddy (Smith, 2002). Then, the field map was estimated and distortion correction was applied to the DTI data using FSL’s FUGUE (Satterthwaite et al., 2014). Finally, the diffusion tensor was modeled and metrics (FA, MD, RD, AD) were estimated at each voxel using FSL’s DTIFIT. 

The same steps except for concatenation are followed for 32 direction DTI data.

**CfN DTI preprocessing script:**  
The current PNC DTI preprocessing pipeline is designed to process both 32 direction and 64 direction data. It is configured to work on the CfN computing cluster. Preprocessing including QA is completed using this scripts: 

[/data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/GO1_DTI_pipeline.sh]   (https://github.com/PennBBL/pncReproc2015Scripts/tree/diffusion/diffusion/dtiPreprocess)
[/data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/GO1_DTI_process.sh]   (https://github.com/PennBBL/pncReproc2015Scripts/tree/diffusion/diffusion/dtiPreprocess)


*Note only GO1_DTI_pipeline.sh needs to be run as GO1_DTI_process.sh is called by GO1_DTI_pipeline.sh

**Steps included in preprocessing:**

1. Conversion of DICOMS to NIFTI file format using [Chris Rorden's dcm2nii.] (http://www.nitrc.org/plugins/mwiki/index.php/dcm2nii:MainPage)
2. Concatenation of the two 32 direction DWI series. (64 direction data only)
3. Automated Quality Assurance (QA).
4. Submission to Grid for batch processing
5. Creation of brain mask using FSL's [FMRIB58 FA template.](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FMRIB58_FA)
6. Motion and eddy current correction using FSL's [eddy tool.](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/eddy)
7. Extraction of detailed motion parameters.
8. Rotation of diffusion encoding direction file (bvecs).
9. Distortion Correction using B0 image using FSL's [FUGUE.](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE)
10. Tensor Estimation using FSL's [FDT Toolbox.](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide)

Details of each of these steps are documented below. 

**Preparation of DWI data and Quality Assurance**

The following script runs Steps 1-4 above:

[/data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/GO1_DTI_pipeline.sh]   (https://github.com/PennBBL/pncReproc2015Scripts/tree/diffusion/diffusion/dtiPreprocess)

* Input file to GO1_DTI_pipeline.sh is a .csv file that includes IDs ($bblid_$scanid"xdate")  

```
Example
/data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/sublists/first_set.csv
```

* Actual input data to the DTI_pipeline script is raw DICOM images:

```
Examples
/data/joy/BBL/studies/pnc/rawData/$bblid/$subid/DTI_2x32_35/*.dcm
/data/joy/BBL/studies/pnc/rawData/$bblid/$subid/DTI_2x32_36/*.dcm
```

**Output directories:**

* Separate output directories are created for 32 and 64 direction data. 
```
Examples:
/data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$subid/DTI_64
/data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$subid/DTI_32
```

**Steps 1 & 2: Conversion of DICOMS to NIFTI file format and Concatenation of 64 direction data**

* This preprocessing script creates NIFTI images, direction (bvecs) and weighting (bvals) text files. The process differs for 32 and 64 direction data.

  **64 directions**

* Mark Elliott's sequence2nifti.sh script is used with the DTI_CONCAT flag. This subscript merges the two DWI series, including the bvecs and bvals text files:

```
Example:
/home/melliott/scripts/sequence2nifti.sh DTI_CONCAT $output $input_dicoms_1 $input_dicoms_2
```
  
* Inputs are the raw DICOMS from input folder 1 and input folder 2 

* Output is the merged 64 direction nifti and is located raw_merged_folder for each subject.

```
Example:
/data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$subid/DTI_64/raw_merged_dti/
```

  **32 directions**

* Standard mricron ([Chris Rorden](http://www.cabiatl.com/mricro/mricron/dcm2nii.html)) conversion is used with the following calls:

```
Example:
/share/apps/mricron/ver_2015_06_01/dcm2nii -g N -p N -d N -e N -i N -v Y -f Y -r N -o $output_folder $input_folder
``` 

Flag explanation: 

-g: gzip output

-p: protocol in filename

-d: date in filename

-e: Events (series/acq) in filename

-i: ID in filename

-v: convert every image in directory

-f: source filename

-r: reorient image to nearest orthogonal 

-o: Output directory used


* All 32 and 64 direction data are then converted from .nii to .nii.gz using the following command:
  
```
Example:
/share/apps/fsl/5.0.8/bin/fslchfiletype NIFTI_GZ $nifti_output_from_conversion
```

**Step 3: Automated Quality Assurance (QA)**

* Details on the QA procedure can be found in [Roalf et al., 2016](https://www.ncbi.nlm.nih.gov/pubmed/26520775) and on this [wiki page.](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Quality-Assurance-for-diffusion-weighted-imaging-data)
 
* Input to the QA script is the NIFTI (.nii.gz) file generated above and the associated b-Values file (bvals) and  b-Vectors (bvecs) file.

Input NIFTI and bvals and bvecs are located in the following folders for 64 and 32 direction data: 

```
Examples:
/data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$subid/DTI_64/raw_merged_dti
/data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$subid/DTI_32/raw_dti
```

The following command runs the QA procedure and can run as a stand alone script:

```
Example
/home/melliott/scripts/qa_dti_v2.sh -keep $.nii.gz $bval $bvec $output_qa_file
```

**Step 4 Grid submission for batch processing**

* As the QA script completes each subject ID is sequentially added to the $joblist that will submitted for processing. See Step 4.

The following grid submission command is used to start the preprocessing script for each subject in the $joblist

```
Example:
qsub -V -q all.q -S /bin/bash -j y -t 1-${ntasks} /data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/GO1_DTI_process.sh $joblist
```
**The processes of this script are now complete and the processes of the DTI Preprocessing Script now begin**

**DTI Preprocessing Script **

[/data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/GO1_DTI_process.sh]   (https://github.com/PennBBL/pncReproc2015Scripts/tree/diffusion/diffusion/dtiPreprocess)

**Step 5**
Create a DTI coverage mask for each subject by back transforming FSL's FMRIB58 DTI mask to native space (registers a single b=0 dwi image to FMRIB58 DTI FA map) 

    `flirt -dof6 -in qa/*b0mean.nii.gz -ref FMRIB58_FA_1mm.nii.gz -out $id_dwi_n_standard_space.nii.gz -omat $id_dwi_n_standardspace.mat`

Inverse the transformation matrix generated in Step 5 using FSL.

    `convert_xfm -omat $id_std_n_dwi_space.mat -inverse $id_dwi_n_standard_space.mat`

Transform FMRIB58 FA to single subject space

    `flirt -in $FMRIB58_mask.nii.gz -ref qa/*b0_mean.nii.gz -inter nearestneighbour -applyxfm -init $id_std_n_dwi_space.mat -out $id_dtistd_2_mask.nii.gz` 

The final output of this step should be the FMRIB58 mask in subject space. 

**Step 6**
Motion and eddy current correction are implemented using FSL's EDDY tool 

    `eddy --imain=$merged_64_direction_dit --mask=$id_dtistd_2_mask.nii.gz --acqp=$acqparams --index=$indexfile --bvecs=$bvecs --bvals=$bvals --out=eddy/$id_eddy`

Flag explanation: 

 -imain: File containing all the images to estimate distortions for 
 -mask: Mask to indicate brain
 -acqp: File containing the acquisition parameters
 -index: File containing indices for all volumes in --imain into --acqp
 -bvecs: File containing the b-vectors for all volumes in --imain
 -bvals: File containing the b-values for all volumes in --imain
 -out: Basename for output

**Step 7**
Extraction of motion parameters from EDDY corrected data

    `cat $id"_eddy.eddy_parameters" | sed "s/  / /g" | cut  -d " " -f 1-6 > $id.6param.eddy_parameters`

**Step 8**
Rotation of diffusion encoding direction files (bvecs)

-In house rotation script (ME_rotate_bvecs.sh) is used to reorient b-vectors files based on EDDY derived motion parameters.

    `/home/melliott/scripts/ME_rotate_bvecs.sh $bvecs $output_bvecs $id_eddy_eddy_parameters`

**Step 7**
Apply distortion correction 

The creation of the field maps (e.g. rps map) is documented [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps). The application of the rps map is performed by [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh) which has a brief write up which can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#2-apply-b0-maps-to-functional-and-perfusion-acquisitions).

- requires b0map data: *mag1_brain.nii, *rpsmapnii, *mask.nii
- uses first dicom of the 35 direction data to apply the distortion correction 
- uses Mark Elliott's dico_correct_v2.sh (/home/melliott/scripts/dico_corret_v2.sh)
-flag explanation: 
    -n: apply FUGUE correction
    -k: keep intermediate files (default is OFF)
    -f: FLIRT coregister the b0 map to the EPI using provided B0Map magnitude image.

      `/home/melliott/scripts/dico_correct_v2.sh -n -k -f /data/joy/BBL/studies/pnc/processedData/b0mapwT2star/$bblid/$sessionid/*mag1_brain.nii* -e /data/joy/BBL/studies/pnc/rawData/$bblid/$sessionid/DTI_2x32_35/dicoms/*00.dcm $path/$bblid/$sessionid/DTI_64/dico_corrected/$id".dico" /data/joy/BBL/studies/pnc/processedData/b0mapwT2star/$bblid/$sessionid/*rpsmap.nii* /data/joy/BBL/studies/pnc/processedData/b0mapwT2star/$bblid/$sessionid/*mask.nii* $path/$bblid/$sessionid/DTI_64/eddy/$id"_eddy".nii.gz`

**Step 8**
Estimate tensor with confound regressors using rotated b-vectors and distortion corrected NIFTI image

- requires distortion corrected image, dtistd_2_mask, rotated bvecs, bvals, and eddy motion parameters 
- output is FSL's dtifit (more info on dtifit can be found: http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide#DTIFIT)
-flag explanation:
    -k: data input file
    -o: Output base name
    -m: Bet binary mask file
    -r: b vectors file
    -b: b values file

       `logrun dtifit -k $path/$bblid/$sessionid/DTI_64/dico_corrected/$id".dico_dico.nii" -o $path/$bblid/$sessionid/DTI_64/dtifit/"$id"_dti_eddy_rbvecs -m $path/$bblid/$sessionid/DTI_64/raw_merged_dti/$id"_dtistd_2.mask.nii.gz" -r $path/$bblid/$sessionid/DTI_64/corrected_b_files/$id"_dti_merged_rotated".bvec -b $path/$bblid/$sessionid/DTI_64/corrected_b_files/*.bval --cni=$path/$bblid/$sessionid/DTI_64/eddy/$id".6param.eddy_parameters"`

Output should be in standard FSL format.

**Step 9**
Extract QA metrics

- This part of the script extracts the following information from the QA text file and saves a CSV file : clip count, tsnr, gmean, outmax, outmean, outcount, meanABSrms, menRELrms, maxABSrms, maxRELrms

- Output .csv files live here: data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$sessionid/DTI_32/qa/$id_quality.csv
data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$sessionid/DTI_64/qa/$id_quality.csv

Script is complete and final data lives here: 
      `/data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/$bblid/$subid/DTI_64/dtifit`

- DTI data are now ready for advanced registration (e.g. DTITK), post-processing (e.g. TBSS) or streamline estimation (e.g. bedpostx). 