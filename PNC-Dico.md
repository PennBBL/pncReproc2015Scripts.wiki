Example syntax [**modify**]

Step 1.  Make B0

First will have to find both magnitude and phase encoding b0 series-- magnitude is first, but may get hurt by 9/10 transition in series number (but perhaps leading zeros will make it ok).  Would check!

This will be in /BBL/studies/pnc/rawData




Old example loop is here:
/data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/oldExample_b0map_loop_v2.sh

Calls:

/data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/dico_b0calc_v3.sh

Note example syntax
/import/monstrum/BBL_scripts/melliott/dico_b0calc_v2.sh -xmFS2 -T $t1head -B $t1brain $s/b0map/99991_20111222x6217 [b0Series1] [b0Series2] 
Note prefix of BBLID_datexScanid [can grab from path or  raw t1 nifti below]

Note that this does brain extraction by co-registering T1 head to bring T1 brain to dico space and apply that as a mask. 

For T1 head, will need raw NIFTI

/data/jag/BBL/studies/pnc/rawData/99991/20111222x6217/mprage/99991_20111222x6217_t1.nii.gz

For T1 Brain, you want to use the ANTsCT ouptut-- example
/data/jag/BBL/projects/pncReproc2015/antsCT/99991/20111222x6217/ExtractedBrain0N4.nii.gz

Other flags: [please update with rationale after mark's talk]

    -x  Remove spikes from the edges of the fieldmap (i.e. rpsmap.nii) (default = OFF)
    -m  Remove mean value from resulting fieldmap (i.e. rpsmap.nii) (default = OFF)
    -F  Force Nifti results to be RPI orientation
    -S  Sort dicom files by series and instance number [note that this will fix the ordering of the magnitude/phase folders]
    -2  Compute T2* map (default = OFF)

/import/monstrum/BBL_scripts/melliott/dico_correct_v2.sh -n -FS -f $mag1brain ${scanid}_${s} $rpsmap $b0mask $dicomlist

Looks like the dicom_sort isn't working due to paths-- can you troubleshoot?  Am flailing.   

Note that want output to live in b0map folder

/data/jag/BBL/studies/pnc/processedData//b0map/