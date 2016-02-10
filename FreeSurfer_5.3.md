# Reprocessing FS on CFN with v5.3

### Motivation:

After running the FreeSurfer longitudinal pipeline, it was discovered that much of the Go1 5.0 data was overwritten with version 5.3; thus leaving 25% of the sample with a different version. Does not impact Vandekar 2015 (analyses completed before this was done), but did impact ongoing work. GO1 FreeSurfer data had to be reprocessed so all subjects were processed with the same version.

### Scripts Overview:

1) FreeSurfer
* wrapper script: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/surf2grid.sh 
  * calls: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh

The code is broken down into three main sections:
 * Set necessary FreeSurfer variables
 * Check for existing FreeSurfer data
 * Run FreeSurfer 5.3 on individuals without FreeSurfer data

2) QA
* /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
  * also calls: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/aparc.stats.meanthickness.totalarea.sh

The code is broken down into six main sections:
 * Create subcortical volume segmentation csv - aseg stats
 * Create parcellation csv's (for volume, thickness, and area) - aparc stats
 * Create mean QA data charts (thickness and surface area charts)
 * Create CNR and Euler Numbers csv's 
 * Flag  (gray/csf flag, gray/white flag, euler number flag, number outliers rois thickness flag, total outliers) **FIX**
 * Create SNR csv
 * Flag subjects based on whether they are an outlier (>2 SD) on at least one of the following measures:
  * Mean thickness
  * Total surface area
  * Cortical volume
  * Subcortical gray matter
  * Cortical White matter
  * CNR 
  * Euler number
  * SNR
  * ROI- Raw cortical thickness
  * ROI- laterality thickness difference

### Output:

1) FreeSurfer scripts

 * FreeSurfer data for each subject (mri, stats, surf, label)
  * /data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/
 * Log files of FreeSurfer processing for each subject ****FIX****
  * /data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/
 * CNR csv
  * /data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_cnr.txt
 * Left hemisphere Euler number csv
  * /data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_lh_euler.txt
 * Right hemisphere Euler number csv
  * /data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_rh_euler.txt

2) QA scripts (across subjects output)
 * Aseg stats 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aseg.stats/aseg.stats.volume.csv
 * Mean thickness and total area  
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/bilateral.meanthickness.totalarea.csv
 * Left hemisphere thickness 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/lh.aparc.stats.thickness.csv
 * Right hemisphere thickness 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/rh.aparc.stats.thickness.csv
 * Left hemisphere volume 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/lh.aparc.stats.volume.csv
 * Right hemisphere volume 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/rh.aparc.stats.volume.csv
 * CNR and Euler number flags 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr_euler_flags_n2136.csv
 * Overall data (mean thickness, cnr, snr, total area, cortical and subcortical volume, and outliers) 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.n2140.csv


***

### FreeSurfer scripts steps

**Set necessary variables**

* /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/surf2grid.sh
* This script created by MQ on 10/13/15 requires the FreeSurfer output directory (SUBJECTS_DIR), list of subjects (slist) (in the form of a wildcard ls statement in the subjects directory), and log directory (logs). It then does the following:
 + loops through each subject, and creates variables for the bblid (bblid) and subject id (subjid) (unique to timepoint, in the form of datexscanid)
 + locates the T1 structural MPRAGE nifti needed for FreeSurfer processing and creates a variable called infile for this
 + creates FreeSurfer specific directory variables for the subject/timepoint unique output directory (surfpath) where processed FreeSurfer data for that subject/timepoint will be output, and the overall subject directory which FreeSurfer also requires (SUBJECTS_DIR). **Note:** For GO1, GO2, and GO3 FreeSurfer processing the SUBJECTS_DIR is unique to each subject but not to each timepoint. This SUBJECTS_DIR changes for each subject bblid, as per the directory structure set up on CFN (bblid/datexscanid). Previous projects and runs of Freesurfer elsewhere have maintained the same SUBJECTS_DIR for each subject.
 + checks that the subject/timepoint specific output directory (surfpath) is empty, and if not, prints the statement "*-*-*-*-Freesurfer has already been run for this subject-*-*-*-*" and moves on to the next subject. If the surfpath is empty, then the log directory (logs), raw MPRAGE nifti (infile), subject specific but not timepoint specific output directory (SUBJECTS_DIR), and subject/timepoint specific subject id (subjid) are passed to the next script in the pipeline (/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh) which is set up to run on the grid.

2) Run FreeSurfer version 5.3
* /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh
* This script (which runs on the grid) created by MQ on 10/9/15 requires the arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/surf2grid.sh which are described above. It also requires that FreeSurfer version specific environments be specified for FREESURFER_HOME and PERL5LIB. It then does the following:
 + loops through each subject and creates variables from the arguments passed to the script 1) MPRAGE raw nifti (infile), 2) SUBJECTS_DIR (subject (bblid) specific output directory), and 3) subject/timepoint unique id (subjid).
 + runs recon-all -i (initial set up) to create each subject's unique subject/timepoint FS directory structure (surfpath from previous script: /data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/$bblid/$subjid)
 + runs recon-all -all -qcache (all standard FreeSurfer processing) on each subject/timepoint. 
   + -qcache argument usage from recon-all --help
     + Produce the pre-cached files required by the Qdec utility, allowing rapid
analysis of group data.  These files are created by running mris_preproc,
which creates smoothed surface data files sampled to the 'fsaverage'
common-space surface. By default, the surface data for thickness, curv, sulc,
area and jacobian_white are smoothed at 0, 5, 10, 15, 20, and 25 mm FWHM.
If just one set of surface data needs to be processed, then the option
-measure <surfmeas> can follow -qcache, where <surfmeas> is one of: thickness,
curv, sulc, area, jacobian_white or any surface measure. Multiple instances
of -measure <meas> is supported.  The -measuredir option allows
specifying a directory other than the default of surf. Another option is
-fwhm <num> where <num> is a value in mm.  Also, -target <name> allows
specifying a common-space target other than fsaverage (the default).
qcache is also a target for make, eg. recon-all -make qcache
See also: http://surfer.nmr.mgh.harvard.edu/fswiki/Qdec
* **Note:** each subject takes approximately 16-24 hours to run this FreeSurfer process

***

**FreeSurfer Quality Assurance Pipeline:**

* /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
* This script created by MQ on 11/30/15 runs the quality assurance pipeline for FreeSurfer 5.3 on CFN and outputs several csv's with subject specific qa data. This script requires a subject list in the form of a text file (slist) (list of bblid/datexscanid), and for the following FreeSurfer specific environment variables to be set (QA_TOOLS, FREESURFER_HOME). It then does the following by calling the described scripts:

  1) Create subcortical volume segmentation csv - aseg stats
   * Checks to make sure that the aseg.stats csv does not exist, and if it doesn't then make the appropriate directory (/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/stats/aseg.stats) 
   * It then runs asegstats2table which takes each subject's subcortical stats file created by recon-all and outputs the data into a table in which each row is a subject and each column is a segmentation volume (in mm3). **Note:** if a subject is missing their aseg file then that subject is skipped (using the --skip argument to asegstats2table).
   * The output table is /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/stats/aseg.stats/aseg.stats.volume.csv

  2) Create parcellation csv's (for volume, thickness and area) - aparc stats
   * Checks to make sure that the aparc.stats csv does not exist, and if it doesn't then make the appropriate directory (/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/stats/aparc.stats) 
   * Runs the /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/aparc.stats.meanthickness.totalarea.sh script passing it the arguments subject list (slist) and subject bblid specific directory (SUBJECTS_DIR). This script does the following:
     + takes the arguments from the wrapper script (QA.sh) and checks if the subject specific 
     + 
     + 
     + 
   * aparcstats2table for each hemisphere and each measurement (cortical thickness, volume, surface area) is then run which takes each subject's aparc stats file created by recon-all and outputs the data into a table in which each row is a subject and each column is a segmentation volume (in mm3), thickness, or area. **Note:** if a subject is missing their aparc file then that subject is skipped (using the --skip argument to aparcstats2table).
   * The output tables are output to /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/stats/aparc.stats/ with the naming convention of [hemi lh/rh].aparc.stats.[measurement volume/thickness/area].csv

  3) Create mean QA data charts (thickness and surface area charts)

  4) Create CNR and Euler Numbers csvs

  5) Create SNR csv

  6) Flag subjects based on whether they are an outlier (>2sd) in any of the following fields:
     + mean thickness
     + total surface area
     + Cortical volume
     + Subcortical gray matter
     + Cortical White matter
     + CNR
     + SNR
     + ROI-Raw cortical thickness
     + ROI- laterality thickness difference
  * Note: For the ROI based measures we compute number of roi outliers for each subject then compute outliers across subjects for number of ROIs flagged.






