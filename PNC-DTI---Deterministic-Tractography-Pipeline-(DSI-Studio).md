# **OVERVIEW**

The main processing script **pncReproc_run_deterministic_tractography** serves three main functions:

**1.) To generate dilated gray matter parcellations in subject diffusion space**

**2.) To run deterministic tractography in DSI Studio**

**3.) To generate structural connectivity matrices using the newly created parcellations and tractography output**


For every subject, the pipeline currently generates 24 structural brain networks with various node systems and edge weights.

### Node Systems:
- Lausanne 83-region parcellation 
- Lausanne 129-region parcellation 
- Lausanne 234-region parcellation 
- Lausanne 463-region parcellation 
- Lausanne 1015-region parcellation 
- Glasser 360-region cortical parcellation 

### Edge Weights: 
- Streamline count
- Volume-normalized streamline count
- Mean FA across streamlines connecting a node pair
- Mean ADC across streamlines connecting a node pair

After downloading a local version of this repository, you will want to add this line to your .bash_profile, which should include the full path to your local directory containing downloaded scripts:

`# pncReproc Scripts (DTI)`

`PATH=${PATH}:~/pncReproc2015Scripts/diffusion/deterministic_20161201`


# **SAMPLE CONSTRUCTION**
To process n1601 DTI data, I defined a sample where all subjects passed the following requirements:

- **DTI 64-direction acquisition**
`dti64ProtocolValidationStatus == 1` in `/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/n1601_pnc_protocol_validation_params_status_20161220.csv`

- **B0 acquisition** and distortion-correction
`b0ProtocolValidationStatus == 1` in `/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/n1601_pnc_protocol_validation_params_status_20161220.csv`

- **FreeSurfer QA** (Lausanne parcellations depend on FS reconstruction)
`fsFinalExclude==0` in `/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1601_t1QaData_20170306.csv`

# **SUBMITTING JOBS TO CHEAD**

The wrapper script **Submit_pncReproc_deterministic_DTI.sh** runs through a provided subject list to define subject-specific variables. The subject list, defined using the criteria above, was written in "bblid_scanid_date" format:

`/data/joy/BBL/projects/pncReproc2015/diffusionResourceFiles/sublists/baumDti_FSexclude_dti64_b0acquired_n1325_subjList.txt`


The wrapper **Submit_pncReproc_deterministic_DTI.sh** defines input/output directories, and writes out a subject-specific processing script which is submitted as a qsub job. The name of this script should contain some general details about the deterministic tractography parameters. For example:

`/data/joy/BBL/studies/pnc/processedData/diffusion/deterministic_20161201/${bblid}/"${dateid}"x"${scanid}"/logfiles/PNC_DTI_deterministic_tractography_"${bblid}"_"${dateid}"x"${scanid}"_wholeBrain_1mill_10_400mm.sh`

This shell script contains the subject-specific command for **pncReproc_run_deterministic_tractography**, which is described in detail below.

# **INPUT**

- Roalf DTI data (64-direction DTI image corrected for eddy currents, motion, and field distortions)
`/data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/${bblid}/"${dateid}"x"${scanid}"/DTI_64/dico_corrected/"${bblid}"_"${dateid}"x"${scanid}"_dico_dico.nii.gz`

- DTI acquisition parameters (bvecs, bvals, acqparams, index_64)

- Subject-specific mask (registration-based FMRIB58 mask)
`/data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/${bblid}/"${dateid}"x"${scanid}"/DTI_64/raw_merged_dti/"${bblid}"_"${dateid}"x"${scanid}"_dtistd_2_mask.nii.gz`

- Parcellations in native T1 space (e.g., Lausanne, Glasser)
`/data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/${bblid}/${dateid}x${scanid}/GlasserPNCToSubject.nii.gz`

- White matter probability map (e.g., antsCT -- BrainSegmentationPosteriors3)
`/data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/${bblid}/${dateid}x${scanid}/BrainSegmentationPosteriors3.nii.gz`

For more information on Roalf-Rupert DTI pre-processing and mask creation, see: https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-DTI-pipeline 


# **PIPELINE WORKFLOW**

## Step 1: Setup version control for DSI Studio and other applications

`dsiBin="/share/apps/dsistudio/2016-01-25/bin/dsi_studio"`

## Step 2: Build output directory structure

`outDir=/data/joy/BBL/studies/pnc/processedData/diffusion/deterministic_20161201/${bblid}/"${dateid}"x"${scanid}"`

`mkdir -p "${outDir}"/input`

`mkdir -p "${outDir}"/dsiStudioRecon`

`mkdir -p "${outDir}"/tractography/wholeBrain_1mill_10_400mm/connectivity`

`mkdir -p "${outDir}"/roi/GlasserPnc`

`scaleNames=("Scale33" "Scale60" "Scale125" "Scale250" "Scale500") `

`for scale in "${scaleNames[@]}"; do`
    
`mkdir -p "${outDir}"/roi/Lausanne"${scale}"`

`done`


## Step 3: Create dilated parcellations in subject diffusion space

The **GLB_dilate_atlas.m** script performs a modal dilation of the provided atlas in the direction of increasing WM probability. This MATLAB code finds the GM-WM boundary points of the input atlas (i.e. all points where a neighbor is 0, no borders between regions) and dilates the image in the direction of white matter probability larger than the specified ‘wm_prob’ (default=0). The script was written by Urs Braun’s group, and requires the following input:

- Atlas image path (in native T1 space)
- White matter probability map (in native T1 space)
- dilate_n_vox (number of voxels to dilate by; default=4)
- prefix (file output prefix)

**GLB_dilate_atlas.m** generates the following outputs:
- Dilated GM atlas volume
- GM-WM boundary volume for provided atlas
- Dilated GM-WM boundary volume for provided atlas

A modified version of the GM-WM boundary may be used for seeding with probabilistic tractography (FSL _probtrackx_) -- stay tuned for future developments. 

**NOTE:** Dilated atlases are generated in T1 space. We apply transforms from dti2xcp to move atlases into native diffusion space. This pipeline has been updated to use **multi-label** interpolation with _antsApplyTransforms_, which is most accurate option according to Phil Cook. Multi-label interpolation warps and interpolates each label separately, then smooths them, then finds the maximum smoothed value -- so the computation time scales with the number of labels. Moreover, nearest-neighbor interpolation is used _only_ for LausaneScale500 (1015-regions) to minimize compute time.

`## Dilated GM ROIs`

`antsApplyTransforms -d 3 -e 0 -i "${outDir}"/roi/GlasserPnc/${bblid}_"${dateid}"x"${scanid}"_GlasserPNC_dil"${dilate_nVox}".nii.gz -r /data/joy/BBL/studies/pnc/processedData/diffusion/dti2xcp_201606230942/${bblid}/"${dateid}"x"${scanid}"/dti2xcp/${bblid}_"${dateid}"x"${scanid}"_referenceVolume.nii.gz -t /data/joy/BBL/studies/pnc/processedData/diffusion/dti2xcp_201606230942/${bblid}/"${dateid}"x"${scanid}"/coreg/${bblid}_"${dateid}"x"${scanid}"_struct2seq.txt -o "${outDir}"/roi/GlasserPnc/${bblid}_"${dateid}"x"${scanid}"_GlasserPNC_dil"${dilate_nVox}"_dti.nii.gz -n MultiLabel`

`## GM-WM Surface ROIs`

`antsApplyTransforms -d 3 -e 0 -i /data/joy/BBL/studies/pnc/processedData/diffusion/deterministic_20161201/${bblid}/"${dateid}"x"${scanid}"/roi/GlasserPnc/${bblid}_"${dateid}"x"${scanid}"_GlasserPNC_wmSurfaceDil"${dilate_nVox}".nii.gz -r /data/joy/BBL/studies/pnc/processedData/diffusion/dti2xcp_201606230942/${bblid}/"${dateid}"x"${scanid}"/dti2xcp/${bblid}_"${dateid}"x"${scanid}"_referenceVolume.nii.gz -t /data/joy/BBL/studies/pnc/processedData/diffusion/dti2xcp_201606230942/${bblid}/"${date}"x"${scanid}"/coreg/${bblid}_"${date}"x"${scanid}"_struct2seq.txt -o /data/joy/BBL/studies/pnc/processedData/diffusion/deterministic_20161201/${bblid}/"${dateid}"x"${scanid}"/roi/GlasserPnc/${bblid}_"${dateid}"x"${scanid}"_GlasserPNC_wmSurfaceDil"${dilate_nVox}"_dti.nii.gz -n MultiLabel`


## Step 4: Calculate volume for each ROI in each parcellation

Here, I use the AFNI _3dBrickStat_ function to calculate the volume of each node. This info will be used to generate volume-normalized connectivity matrices (see **Step #11**). Example command below for Glasser 360-region parcellation.

`## Glasser`
`for reg in {1..360}; do `
	`echo ${reg}`
	`3dBrickStat -non-zero -count "${outDir}/roi/GlasserPnc/${bblid}_"${dateid}"x"${scanid}"_GlasserPNC_dil"${dilate_nVox}"_dti.nii.gz<${reg}>" 2>>/dev/null 1>> ${outDir}/roi/GlasserPnc/${bblid}_"${dateid}"x"${scanid}"_GlasserPNC_dil"${dilate_nVox}"_dti_roiVol.txt`
`done`

## Step 5: Define DTI input for tractography in DSI Studio

Define input data: symlinks to pre-processed DTI data (eddy, motion, and distortion-corrected DWI; registration-based mask; rotated bvecs & bvals) 

`ln -s /data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/${bblid}/"${dateid}"x"${scanid}"/DTI_64/dico_corrected/"${bblid}"_"${dateid}"x"${scanid}"_dico_dico.nii.gz /data/joy/BBL/studies/pnc/processedData/diffusion/deterministic_20161201/${bblid}/"${dateid}"x"${scanid}"/input/"${bblid}"_"${dateid}"x"${scanid}"_dico_dico.nii.gz`

## Step 6: Mask distortion-corrected DWI with registration-based FMRIB58 mask

`fslmaths /data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/${bblid}/"${dateid}"x"${scanid}"/DTI_64/dico_corrected/"${bblid}"_"${dateid}"x"${scanid}"_dico_dico.nii.gz -mas /data/joy/BBL/studies/pnc/processedData/diffusion/pncDTI_2016_04/${bblid}/"${dateid}"x"${scanid}"/DTI_64/raw_merged_dti/"${bblid}"_"${dateid}"x"${scanid}"_dtistd_2_mask.nii.gz /data/joy/BBL/studies/pnc/processedData/diffusion/deterministic_20161201/${bblid}/"${dateid}"x"${scanid}"/input/"${bblid}"_"${dateid}"x"${scanid}"_masked_dico_dico.nii.gz`

## Step 7: Convert masked DWI to DSI Studio format

Note that the source image here is the masked 4D DWI (71 volumes), which has already been corrected for eddy currents, motion, and field distortions.

`${dsiBin} --action=src --source="${outDir}"/input/"${bblid}"_"${dateid}"x"${scanid}"_masked_dico_dico.nii.gz --bval="${bvals}" --bvec="${bvecs}" --output="${outDir}"/dsiStudioRecon/${bblid}_"${dateid}"x"${scanid}"_masked_dico_dico.src.gz`

## Step 8: Reconstruct the diffusion tensor in DSI Studio
`${dsiBin} --action=rec --thread=8 --source="${outDir}"/dsiStudioRecon/${bblid}_"${dateid}"x"${scanid}"_masked_dico_dico.src.gz --method=${method_num} # method is DTI or DSI`

For DTI reconstruction, ${method_num}=1


## Step 9: Run deterministic tractography in DSI Studio

This step will generate a tractography file (.trk) for each subject. Currently, we use whole-brain (default) seeding and the default deterministic tracking algorithm, discarding all streamlines shorter than 10mm until 1,000,000 total streamlines are reconstructed for each subject.

`${dsiBin} --action=trk --source="${reconstruction}" --method=0 --fiber_count=1000000 --turning_angle=45 --min_length=10 --max_length=400 --output=${tract_dir}/${bblid}_"${dateid}"x"${scanid}"_tractography.trk.gz --export="stat"`

Each subject also has a tractography summary generated, which describes all tracking parameters and summary statistics for the generated .trk file:

`/data/joy/BBL/studies/pnc/processedData/diffusion/deterministic_20161201/${bblid}/${dateid}"x"${scanid}"/tractography/wholeBrain_1mill_10_400mm/${bblid}_"${dateid}"x"${scanid}"_tract_stats_summary.txt`


## Step 10: Generate structural connectivity matrices in DSI Studio 

This command will generate structural connectivity matrices using the provided parcellation (example for Glasser shown below). This parcellation must be in native diffusion space. You can specify _connectivity_value_, which defines the edge weights in the generated connectivity matrices.

`"${dsiBin}" --action=ana --source="${reconstruction}" --tract="${tractography}" --connectivity="${outDir}"/roi/GlasserPnc/${bblid}_"${dateid}"x"${scanid}"_GlasserPNC_dil"${dilate_nVox}"_dti.nii.gz --connectivity_value=count,ncount,fa,adc,mean_length --connectivity_type=end`

For more information on the different options for generating connectivity matrices, see the DSI Studio manual: 

http://dsi-studio.labsolver.org/Manual/command-line-for-dsi-studio#TOC-Tract-specific-analysis-voxel-based-analysis-connectivity-matrix-and-network-measures


## Step 11: Generate volume-normalized streamline count matrices

The final step creates volume-normalized streamline count matrices using **ROI_volNorm.m**. This step relies on the text files generated earlier (see **Step #4**), which contain regional volumes for a given parcellation. **ROI_volNorm.m** requires the following inputs:

- Path to text file containing regional volumes (from Step #4)
- Path to streamline count connectivity matrix you want to normalize
- Output path

`ROIvol_path=${outDir}/roi/GlasserPnc/${bblid}_"${tp}"x"${scanid}"_GlasserPNC_dil"${dilate_nVox}"_dti_roiVol.txt`

`adjmatpath=${glasserDir}/${bblid}_"${tp}"x"${scanid}"_GlasserPNC_streamlineCount.mat`

`outpath=${glasserDir}/${bblid}_"${tp}"x"${scanid}"_GlasserPNC_volNormStreamline.mat`

`pushd ${workingDir}`
    
`matlab -nosplash -nodesktop -r "ROI_volNorm ${ROIvol_path} ${adjmatpath} ${outpath}; exit()"`
    
`popd`

Here, ${workingDir} should be set to your local git-pull directory.