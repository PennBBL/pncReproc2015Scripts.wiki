# **Reprocessing FS on CFN with v5.3**

# Motivation:

After running the FreeSurfer longitudinal pipeline, it was discovered that much of the Go1 5.0 data was overwritten with version 5.3; thus leaving 25% of the sample with a different version. Does not impact Vandekar 2015 (analyses completed before this was done), but did impact ongoing work. GO1 FreeSurfer data had to be reprocessed so all subjects were processed with the same version.

### Scripts Overview:

* wrapper script: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/surf2grid.sh   
  * calls: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh

Runs FreeSurfer version 5.3. The code is broken down into two main sections:
 * Set necessary FreeSurfer variables and check for existing FreeSurfer data
 * Run FreeSurfer 5.3 on individuals without FreeSurfer data 

# Output:

 * FreeSurfer data for each subject (mri, stats, surf, label)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/
 * Log files (.o and .e) for each subject
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/logs/  

***

# FreeSurfer Processing:

###Set necessary variables and check for existing FreeSurfer data

**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/surf2grid.sh  

**Requires:**  
  * FreeSurfer output directory (SUBJECTS_DIR)  
    `export SUBJECTS_DIR="/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53"`
  * List of subjects (slist) (in the form of a wildcard ls statement in the subjects directory)  
     `slist=$(ls -d /data/joy/BBL/studies/pnc/rawData/*/*x*)` 
  * MPRAGE nifti (infile)
  * Full path to log files
     `logs="/data/joy/BBL/projects/pncReproc2015/freesurfer/logs"`

**Steps:**  

1)  loops through each subject, and creates variables for the bblid (bblid), subject id (subjid) (unique to timepoint, in the form of datexscanid), MPRAGE nifti (infile), the subject/timepoint specific directory (surfpath), and the subject specific directory (SUBJECTS_DIR)  