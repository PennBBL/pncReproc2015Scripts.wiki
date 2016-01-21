__Example syntax [**modify**]

Step 1.  Make B0

First will have to find both magnitude and phase encoding b0 series-- magnitude is first, but may get hurt by 9/10 transition in series number (but perhaps leading zeros will make it ok).  Would check!

This will be in /BBL/studies/pnc/rawData




Old example loop is here:
/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/oldExample_b0map_loop_v2.sh

Calls:

/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/dico_b0calc_v3.sh

Note example syntax
/import/monstrum/BBL_scripts/melliott/dico_b0calc_v2.sh -xmFS2 -T $t1head -B $t1brain $s/b0map/99991_20111222x6217 [b0Series1] [b0Series2] 
Note prefix of BBLID_datexScanid [can grab from path or  raw t1 nifti below]

Note that this does brain extraction by co-registering T1 head to bring T1 brain to dico space and apply that as a mask. 

For T1 head, will need raw NIFTI

/data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/mprage/99991_20111222x6217_t1.nii.gz

For T1 Brain, you want to use the ANTsCT ouptut-- example
/data/joy/BBL/projects/pncReproc2015/antsCT/99991/20111222x6217/ExtractedBrain0N4.nii.gz

Other flags: [please update with rationale after mark's talk]

    -x  Remove spikes from the edges of the fieldmap (i.e. rpsmap.nii) (default = OFF)
    -m  Remove mean value from resulting fieldmap (i.e. rpsmap.nii) (default = OFF)
    -F  Force Nifti results to be RPI orientation
    -S  Sort dicom files by series and instance number [note that this will fix the ordering of the magnitude/phase folders]
    -2  Compute T2* map (default = OFF)

/import/monstrum/BBL_scripts/melliott/dico_correct_v2.sh -n -FS -f $mag1brain ${scanid}_${s} $rpsmap $b0mask $dicomlist

Looks like the dicom_sort isn't working due to paths-- can you troubleshoot?  Am flailing.   

Note that want output to live in b0map folder

/data/joy/BBL/studies/pnc/processedData//b0map/







**AFGR's instructions for how he produced DICO'ed images begins down here**

**1.) Create the B0 Maps**

Script to Use: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/dico_b0calc_v4_afgr.sh

Syntax: dico_b0calc_v4_afgr.sh _outputDirectoryPath_ _RawB0MagnitudeMapDirectory_ _RawB0PhaseMapDirectory_ _rawT1_ _extractedT1_

Example call: dico_b0calc_v4_afgr.sh \		
   /data/joy/BBL/studies/pnc/processedData/b0map/99991/20111222x6217 \		
   /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/B0MAP_S006/ \		
   /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/B0MAP_S007/ \		
   /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/mprage/99991_20111222x6217_t1.nii.gz \		
   /data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/99991/20111222x6217/ExtractedBrain0N4.nii.gz
(Note that the -T and -B flags are not used in the call.)

Motivation: This script is performs some magic which happens to be way above AFGR's head. AFGR is currently waiting for a full explanation of DICO from Mark - where upon he will update this section. 

Example Output Directory:/data/joy/BBL/studies/pnc/processedData/b0map/99991/20111222x6217

Example Output Contents:
99991_20111222x6217_mag1_brain.nii
99991_20111222x6217_mag1.nii
99991_20111222x6217_mag2.nii
99991_20111222x6217_mask.nii
99991_20111222x6217_rpsmap.nii
99991_20111222x6217_shims.txt
99991_20111222x6217_sortresult.txt

AFGR used the script named runB0Calc.sh to create all of the B0 maps

**2.) Apply B0 Maps to Functional and Perfusion acquisitions**

Script to Use: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/applyDicoCorrectWrapper.sh

Syntax: applyDicoCorrectWrapper.sh -r _rpsmaps.txt_ -e _sgeerroroutputpath_ -o _sgroutputpath_ -l _scripterroroutput_ 

      -r is a list of rps maps (which is the output from dico_b0calc_v4_afgr.sh) in a text file

Motivation: This script will apply the distortion correction to all of the functional and perfusion images stored in the pnc directory.

Example Output Directory:/data/joy/BBL/studies/pnc/processedData/idemo/dico/99991/20111222x6217

Example Output Contents:
99991_20111222x6217_dico.nii      
99991_20111222x6217_shims.txt
99991_20111222x6217_shiftmap.nii

Notes: Each sequence is given a dico directory, within the dico output for the specified subject a *_dico.nii image will be created - this is the corresponding sequences distortion corrected images. This script will only work for the pnc data structure at the moment. 