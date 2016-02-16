# **Reprocessing FS on CFN with v5.3**

# Motivation:

After running the FreeSurfer longitudinal pipeline, it was discovered that much of the Go1 5.0 data was overwritten with version 5.3; thus leaving 25% of the sample with a different version. Does not impact Vandekar 2015 (analyses completed before this was done), but did impact ongoing work. GO1 FreeSurfer data had to be reprocessed so all subjects were processed with the same version.

# Scripts Overview:

### FreeSurfer Processing
* wrapper script: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/surf2grid.sh   
  * calls: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh

Runs FreeSurfer version 5.3. The code is broken down into two main sections:
 * Set necessary FreeSurfer variables and check for existing FreeSurfer data
 * Run FreeSurfer 5.3 on individuals without FreeSurfer data

### QA Pipeline
* /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
  * also calls: 
    * /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/aparc.stats.meanthickness.totalarea.sh
    * /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/cnr_euler_number_calculation.sh
    * /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/flag_outliers.R  
    * /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/cnr_euler_qa.R

Runs the quality assurance pipeline for FreeSurfer 5.3 on CFN and outputs several csv's with subject specific QA data. The code is broken down into seven main sections:
 * Create subcortical volume segmentation csv - aseg stats
 * Create mean QA data charts (thickness and surface area charts)
 * Create parcellation csv's - aparc stats
 * Create CNR and Euler Numbers csv's 
 * Flag  (gray/csf flag, gray/white flag, euler number flag, number outliers rois thickness flag, total outliers)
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

# Output:

### FreeSurfer Processing

 * FreeSurfer data for each subject (mri, stats, surf, label)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/
 * Log files (.o and .e) for each subject
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/logs/

### QA Pipeline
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
 * Left hemisphere area 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/lh.aparc.stats.area.csv
 * Right hemisphere area 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/rh.aparc.stats.area.csv
 * Euler number data
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/euler_number.csv
 * CNR data
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/cnr_buckner.csv
 * CNR and Euler number flags 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr_euler_flags_n2136.csv
 * Overall data (mean thickness, cnr, snr, total area, cortical and subcortical volume, and outliers) 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.n2140.csv
 * CNR csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_cnr.txt
 * Left hemisphere Euler number csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_lh_euler.txt
 * Right hemisphere Euler number csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_rh_euler.txt  
 * Correlation matrix of cnr and euler numbers  
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_fs53_cnr_euler_correlation_table.csv  
 * Correlation matrix of cnr/euler numbers and auto qa
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_fs53_cnr_euler_autoqa_correlation_table.csv  
 * Plots of cnr and euler number distributions  
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_fs53_cnr_euler_distribution_plots.pdf  
 * CNR and euler number flags csv  
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr_euler_flags_n2136.csv  
 * SNR csv 
   * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/snr.txt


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

2)  locates the T1 structural MPRAGE nifti needed for FreeSurfer processing and creates a variable called infile for this  

3)  creates FreeSurfer specific directory variables for the subject/timepoint unique output directory (surfpath) where processed FreeSurfer data for that subject/timepoint will be output, and the overall subject directory which FreeSurfer also requires (SUBJECTS_DIR).  

   (Steps 1-3)  
 
    for i in $slist; do  
          #get bblid, datexscanid, and MPRAGE nifti  
          bblid=`echo $i | cut -d "/" -f 8`  
          subjid=`echo $i | cut -d "/" -f 9`  
          echo $subjid  
          infile=`ls -d $i/mprage*/*_t1.nii.gz`  
          #get the working subjects folder for that subject  
          surfpath=`ls -d /data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/$bblid/$subjid`  
          SUBJECTS_DIR="/data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/$bblid"  
  
4)  checks that the subject/timepoint specific output directory (surfpath) is empty, and if not, prints the statement  
`*-*-*-*-Freesurfer has already been run for this subject-*-*-*-*`  
and moves on to the next subject.  

5)  If the surfpath is empty, then the raw MPRAGE nifti (infile), subject specific but not timepoint specific output directory (SUBJECTS_DIR), and subject/timepoint specific subject id (subjid) are passed to the next script in the pipeline (/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh) which is set up to run on the grid.  

`qsub -V -e $logs -o $logs -q all.q -S /bin/bash /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh $infile $SUBJECTS_DIR $subjid`  

6) The script then moves on to the next subject in the loop and performs the same steps  

**Notes:**  
  * For GO1, GO2, and GO3 FreeSurfer processing the SUBJECTS_DIR is unique to each subject but not to each timepoint. This SUBJECTS_DIR changes for each subject bblid, as per the directory structure set up on CFN (bblid/datexscanid). Previous projects and runs of Freesurfer elsewhere have maintained the same SUBJECTS_DIR for each subject.


###Run FreeSurfer version 5.3
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/freesurfer_grid_submission.sh  

**Requires:**  
  * arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/surf2grid.sh 
    * MPRAGE raw nifti (infile)
    * subject (bblid) specific output directory (SUBJECTS_DIR)
    * subject/timepoint unique id (subjid))
  * FreeSurfer version specific environments (FREESURFER_HOME and PERL5LIB)  

**Steps:**   

1) creates variables from the arguments passed to the script.  

    export FREESURFER_HOME="/share/apps/freesurfer/5.3.0"     
    export SUBJECTS_DIR=$2  
    export PERL5LIB="/share/apps/freesurfer/5.3.0/mni/lib/perl5/5.8.5"  
    mprage=$1  
    subjid=$3

2) runs recon-all -i (initial set up) to create each subject's unique subject/timepoint FS directory structure (surfpath from previous script: /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/$bblid/$subjid)  

`recon-all -i $mprage -subjid $subjid `  

3) runs recon-all -all -qcache (all standard FreeSurfer processing) on each subject/timepoint.  

`recon-all -subjid $subjid -all -qcache`  
   
**Notes:**   
  * runs on sge and each subject takes approximately 16-24 hours to run this FreeSurfer process
  * -qcache argument usage from recon-all --help:
    * Produce the pre-cached files required by the Qdec utility, allowing rapid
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
  * See also: http://surfer.nmr.mgh.harvard.edu/fswiki/Qdec

***

# QA Pipeline:

**Wrapper Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh  

**Requires:**  
 * subject list in the form of a text file (slist) (list of bblid/datexscanid)  
Example:  
    100031/20100918x3818  
    100050/20130810x8309  
    100056/20101023x4008  
    100088/20120514x6853  

 * Full path to directory for output csv's to be output to  
    `export output_dir=/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3`  

 * FreeSurfer specific environment variables to be set (QA_TOOLS, FREESURFER_HOME)  
    `export SUBJECTS_DIR=/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53`    
    `export QA_TOOLS=/data/joy/BBL/applications/QAtools_v1.1/`    
    `export FREESURFER_HOME=/share/apps/freesurfer/5.3.0/`    
    `export PATH=$FREESURFER_HOME/bin/:$PATH` 

###Create subcortical volume segmentation csv - aseg stats  
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh  

**Steps:**  

1) Checks to make sure that the aseg.stats csv does not exist, and if it doesn't then make the appropriate directory (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aseg.stats)  

    if [ ! -e "$output_dir/aseg.stats" ]; then  
	mkdir -p $output_dir/aseg.stats
    fi  


2) It then runs asegstats2table which takes each subject's subcortical stats file created by recon-all and outputs the data into a table in which each row is a subject and each column is a segmentation volume (in mm3). If a subject is missing their aseg file then that subject is skipped (using the --skip argument to asegstats2table).  

    `asegstats2table --subjectsfile=$slist -t $output_dir/aseg.stats/aseg.stats.volume.csv -m volume --skip`  
 
3) The output table is /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aseg.stats/aseg.stats.volume.csv  

###Create mean QA data charts (thickness and surface area charts)
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/aparc.stats.meanthickness.totalarea.sh  

**Requires:**  
  * Arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
     * subject list (slist)
     * subject bblid specific directory (SUBJECTS_DIR)  
     * full path of directory where csv should be output (output_dir)  

**Steps:**  

1) Sets variables based on those passed by wrapper script

    export OUTPUT_DIR=$2    
    export SUBJECTS_DIR=$3  
    slist=$1  

2) Checks to make sure that the aparc.stats csv does not exist, and if it doesn't then make the appropriate directory (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats)  

    if [ ! -e $OUTPUT_DIR/aparc.stats ]; then  
	  mkdir $OUTPUT_DIR/aparc.stats   
    fi  

3) Creates and outputs headers to the aggregate file /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/bilateral.meanthickness.totalarea.csv  

    `echo bblid,scanid,rh.meanthickness,rh.totalarea,lh.meanthickness,lh.totalarea > $OUTPUT_DIR/aparc.stats/bilateral.meanthickness.totalarea.csv`  

4) Loops through subjects and pulls bblid and scanid from slist    

     for i in $(cat $slist); do  
         bblid=$(echo $i | cut -d"/" -f1)  
         scanid=$(echo $i | cut -d"/" -f2)  
  
5) Checks for the subject's right and left aparc.stats files  

6) If those files don't exist it prints "no rh/lh.aparc.stats file for bblid/datexscanid"   

7) If the files do exist, it greps for "MeanThickness" and "SurfArea" in each subject's aparc stats file created by recon-all  

   (Steps 5-7)  

    ### RH MEAN THICKNESS AND TOTAL AREA ###
    ########################################
         subdir=$SUBJECTS_DIR/$i  
         if [ ! -e "$subdir/stats/rh.aparc.stats" ]; then  
            echo "no rh.aparc.stats file for" $i  
            rmt="NA"  
            rta="NA"  
          else  
             string=`grep MeanThickness,  $subdir/stats/rh.aparc.stats`   
             rmt=`echo $string | cut -d "," -f 4`  
             string=`grep SurfArea,  $subdir/stats/rh.aparc.stats`   
             rta=`echo $string | cut -d "," -f 4`  
          fi  
		
    ### LH MEAN THICKNESS AND TOTAL AREA ###  
    ######################################## 
         if [ ! -e "$subdir/stats/lh.aparc.stats" ]; then  
             echo "no lh.aparc.stats file for" $i  
             lmt="NA"  
             lta="NA"  
         else  
             string=`grep MeanThickness,  $subdir/stats/lh.aparc.stats`   
             lmt=`echo $string | cut -d "," -f 4`  
             string=`grep SurfArea,  $subdir/stats/lh.aparc.stats`   
             lta=`echo $string | cut -d "," -f 4`  
          fi  

8) It outputs this data into the table /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/bilateral.meanthickness.totalarea.csv  

    `echo $bblid,$scanid,$rmt,$rta,$lmt,$lta >> $OUTPUT_DIR/aparc.stats/bilateral.meanthickness.totalarea.csv`

###Create parcellation csv's - aparc stats 
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh  

**Steps:**   

1) Run aparcstats2table on each hemisphere/measure combination (left and right hemispheres for volume, thickness, and area). Subject's without aparc stats files are skipped using the --skip flag  

2) Outputs this parcelation data into 6 tables in /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/ with the naming convention of [hemi lh/rh].aparc.stats.[measurement volume/thickness/area].csv  

   (Steps 1-2)  

    aparcstats2table --hemi lh --subjectsfile=$slist -t $output_dir/aparc.stats/lh.aparc.stats.thickness.csv -m thickness --skip    
    aparcstats2table --hemi rh --subjectsfile=$slist -t $output_dir/aparc.stats/rh.aparc.stats.thickness.csv -m thickness --skip    
    aparcstats2table --hemi lh --subjectsfile=$slist -t $output_dir/aparc.stats/lh.aparc.stats.volume.csv -m volume --skip    
    aparcstats2table --hemi rh --subjectsfile=$slist -t $output_dir/aparc.stats/rh.aparc.stats.volume.csv -m volume --skip    
    aparcstats2table --hemi lh --subjectsfile=$slist -t $output_dir/aparc.stats/lh.aparc.stats.area.csv --skip    
    aparcstats2table --hemi rh --subjectsfile=$slist -t $output_dir/aparc.stats/rh.aparc.stats.area.csv --skip  

###Create CNR and Euler Numbers csv's
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/cnr_euler_number_calculation.sh  

**Requires:**  
   *  Arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
     * subject list (slist) (/data/joy/BBL/studies/pnc/subjectData/go1_go2_freesurfer53_qa_run_list.txt)
     * subject bblid specific directory (SUBJECTS_DIR)
     * full path to directory where files should be output (output_dir)
     * subject specific surf directory (surf)
     * subject specific mri directory (mri)
     * FreeSurfer specific environments be set (FREESURFER_HOME and QA_TOOLS)  

**Steps:**  

1) Sets variables based on those passed by wrapper script  

    export SUBJECTS_DIR=$2 
    export OUTPUT_DIR=$3
    slist=$1  
    outdir=$OUTPUT_DIR/cnr 
    file=$outdir/cnr_buckner.csv  
    euler_file=$outdir/euler_number.csv  

2) Creates and outputs headers to the aggregate files /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/cnr_buckner.csv and /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/euler_number.csv  

    echo "bblid,scanid,total,graycsflh,graycsfrh,graywhitelh,graywhiterh" > $file    
    echo "bblid,scanid,left_euler,right_euler" > $euler_file  
 
3) Loops through subjects and pulls bblid and scanid from slist and creates variables for the surf and mri directories  

    for i in $(cat $slist);do  
      bblid=$(echo $i | cut -d"/" -f1)  
      scanid=$(echo $i | cut -d"/" -f2)  
      echo "working on subject" $i  
      surf=`ls -d $SUBJECTS_DIR/$i/surf`    
      mri=`ls -d $SUBJECTS_DIR/$i/mri`   

4) Runs mri_cnr on the orig.mgz file to calculate cnr and outputs all measures into their subject specific CNR file (/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_cnr.txt)  
  
    `mri_cnr $surf $mri/orig.mgz > $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_cnr.txt"`  

5) Create variables for total cnr, gray/csf for left and right hemispheres and gray/white for left and right hemispheres    

    #create variables for total cnr, gray/csf for left and right hemispheres and gray/white for left and right hemispheres (total and cnr variables are grepping the information from the subject specific file, the 			variables then need to be cut in order to get just the number)     

     total=`grep "total CNR" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_cnr.txt"`  
     total2=`echo $total |cut -f 4 -d " "`  
     cnr=`grep "gray/white CNR" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_cnr.txt"`  
     graycsflh=`echo $cnr | cut -d "," -f 2 | cut -d "=" -f 2 | cut -d " " -f 2`  
     graycsfrh=`echo $cnr | cut -d "," -f 3 | cut -d "=" -f 2 | cut -d " " -f 2`  
     graywhitelh=`echo $cnr | cut -d "," -f 1 | cut -d "=" -f 2 | cut -d " " -f 2`  
     graywhiterh=`echo $cnr | cut -d "," -f 2 | cut -d "=" -f 3 | cut -d " " -f 2`    

6) Outputs CNR data into an appended table (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/cnr_buckner.csv)   

    `echo $bblid,$scanid,$total2,$graycsflh,$graycsfrh,$graywhitelh,$graywhiterh >> $file`  

7) Runs mris_euler on the lh.orig.nofix and rh.orig.nofix files to calculate euler numbers for left and right hemispheres and outputs all measures into their subject specific euler files (/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_lh_euler.txt and /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_rh_euler.txt)  
 
    script -c "mris_euler_number $surf/lh.orig.nofix" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_lh_euler.txt"  
    script -c "mris_euler_number $surf/rh.orig.nofix" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_rh_euler.txt"  

8) Creates variables for left and right euler numbers by grepping from the lh/rh_euler.txt files  
 
    left=`grep ">" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_lh_euler.txt" | cut -d ">" -f 1 | cut -d "=" -f 4 | cut -d " " -f 2`  
    right=`grep ">" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_rh_euler.txt" | cut -d ">" -f 1 | cut -d "=" -f 4 | cut -d " " -f 2`

9) Outputs Euler number data into an appended table (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/euler_number.csv)  

    `echo  $bblid,$scanid,$left,$right >> $euler_file`  

**Notes:**  
  * mris_euler must be run with script -c preceeding it so that the output can be put into a file  
  * The methods for this script were obtained from Chalavi, et al, BMC medical Imaging, 2012. doi:10.1186/1471-2342-12-27. [http://www.biomedcentral.com/1471-2342/12/27](http://www.biomedcentral.com/1471-2342/12/27)

###Flag  (gray/csf flag, gray/white flag, euler number flag, number outliers rois thickness flag, total outliers)
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/cnr_euler_qa.R

**Requires:**  
   *  Arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
     * full path to directory where csv's should be output (output_dir)  
   * Demographic data from the GO1 data release (/data/joy/BBL/studies/pnc/subjectData/n1601_go1_datarel_073015.csv)  

**Steps:**  

1) Sets variables based on those passed by wrapper script and read in cnr and euler number csv's  

    output.dir<-commandArgs(TRUE)[1]  
    cnr_data<- read.csv("output.dir/cnr/cnr_buckner.csv")  
    euler_data<- read.csv("output.dir/cnr/euler_number.csv")  

2) Merge the files together into one data file and exclude the subjects that failed freesurfer processing (in this sample 4 subjects failed due to very poor scan quality and high motion)  

    data<- cnr_data  
    data$left_euler<- euler_data$left_euler[match(data$scanid,euler_data$scanid)]  
    data$right_euler<- euler_data$right_euler[match(data$scanid,euler_data$scanid)]  

    exclude_list<- c("20100910x3805","20101030x4047","20110716x5387","20110506x4981")  
    data<- data[which(! data$scanid %in% exclude_list),]  

3) Create a data frame with r values of the correlations of cnr and euler numbers and output correlation matrix  

    cor_cnr_euler_table<- data.frame("measure"=c("gray/csf lh","gray/csf rh", "gray/white lh","gray/white rh","left_euler","right_euler"),"gray_csf_lh"=c(cor(data$graycsflh,data$graycsflh),cor(data$graycsflh,data$graycsfrh),cor(data$graycsflh,data$graywhitelh),cor(data$graycsflh,data$graywhiterh),cor(data$graycsflh,data$left_euler),cor(data$graycsflh,data$right_euler)),"gray_csf_rh"=c(cor(data$graycsfrh,data$graycsflh),cor(data$graycsfrh,data$graycsfrh),cor(data$graycsfrh,data$graywhitelh),cor(data$graycsfrh,data$graywhiterh),cor(data$graycsfrh,data$left_euler),cor(data$graycsfrh,data$right_euler)),"gray_white_lh"=c(cor(data$graywhitelh,data$graycsflh),cor(data$graywhitelh,data$graycsfrh),cor(data$graywhitelh,data$graywhitelh),cor(data$graywhitelh,data$graywhiterh),cor(data$graywhitelh,data$left_euler),cor(data$graywhitelh,data$right_euler)),"gray_white_rh"=c(cor(data$graywhiterh,data$graycsflh),cor(data$graywhiterh,data$graycsfrh),cor(data$graywhiterh,data$graywhitelh),cor(data$graywhiterh,data$graywhiterh),cor(data$graywhiterh,data$left_euler),cor(data$graywhiterh,data$right_euler)),"left_euler"=c(cor(data$left_euler,data$graycsflh),cor(data$left_euler,data$graycsfrh),cor(data$left_euler,data$graywhitelh),cor(data$left_euler,data$graywhiterh),cor(data$left_euler,data$left_euler),cor(data$left_euler,data$right_euler)),"right_euler"=c(cor(data$right_euler,data$graycsflh),cor(data$right_euler,data$graycsfrh),cor(data$right_euler,data$graywhitelh),cor(data$right_euler,data$graywhiterh),cor(data$right_euler,data$left_euler),cor(data$right_euler,data$right_euler)))  

    #write table out
    write.csv(cor_cnr_euler_table,"/data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_fs53_cnr_euler_correlation_table.csv")  


###Create SNR csv  
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh  

**Steps:**  

1)  loop through subjects (slist) and run QA_TOOLS recon checker, not checking aseg data, output order of files, or logfile status for outliers or errors and without taking snapshots and output this information into a temporary file  

    for i in $(cat $slist); do  
    $QA_TOOLS/recon_checker -s $i -nocheck-aseg -nocheck-status -nocheck-outputFOF -no-snaps  
    done > temp.txt  

2)  grep for white matter snr results and output this into a different temp file along with subject id  

    grep "wm-anat-snr results" temp.txt | cut -d"(" -f2 | cut -d")" -f1 >temp2.txt  
    for i in $(cat -n temp.txt | grep "wm-anat-snr results" | cut -f1); do  
    echo $(sed -n "$(echo $i +2 | bc)p" temp.txt | cut -f1)  
    done > temp3.txt 

3)  append each subject's snr data into the snr.txt file (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/snr.txt)  

4)  remove temporary files

###Flag subjects based on whether they are an outlier (>2sd) in any of the following fields
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/flag_outliers.R  

**Requires:**  
   *  Arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
     * subjects directory (subjects.dir)  

**Steps:**  

1) Create directory variables  

    stats.dir<-file.path(subjects.dir, 'stats')  
    aparc.dir<-file.path(stats.dir, 'aparc.stats')  
    aseg.dir<-file.path(stats.dir, 'aseg.stats')  
    area.dir<-file.path(stats.dir, 'aparc.stats/area')  
    curvature.dir<-file.path(stats.dir, 'aparc.stats/curvature')  

2)  Create variables for files  

    mean.file<-file.path(aparc.dir, 'bilateral.meanthickness.totalarea.csv')  
    cnr.file<-file.path(stats.dir, 'cnr/cnr_buckner.csv')  
    snr.file<-file.path(stats.dir, 'cnr/snr.txt')  
    aseg.volume.file<-file.path(aseg.dir, 'aseg.stats.volume.csv')  
    lh.thickness.file<-file.path(aparc.dir, 'lh.aparc.stats.thickness.csv')  
    rh.thickness.file<-file.path(aparc.dir, 'rh.aparc.stats.thickness.csv')  

3)  Read in mean, cnr, snr, and aseg data and merge into a file called full   

    mean.data<-read.csv(mean.file, strip.white=TRUE)
    mean.data$meanthickness<-rowMeans(mean.data[, c('rh.meanthickness', 'lh.meanthickness')])
    mean.data$totalarea<-rowSums(mean.data[, c('rh.totalarea', 'lh.totalarea')])
    mean.data<-mean.data[,!(grepl('lh', names(mean.data)) | grepl('rh', names(mean.data)))]
    cnr.data<-read.csv(cnr.file, strip.white=TRUE, header=FALSE)
    full<-mean.data
    full$cnr<- cnr.data$V3[match(full$scanid,cnr.data$V2)]
    snr.data<-try(read.table(snr.file, strip.white=TRUE, header=FALSE, col.names=c('subject', 'snr')))
    if(is.data.frame(snr.data)){
         snr.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(snr.data$subject), split="/")), 2, as.character)
         snr.data<-snr.data[,-1]
        full$snr<- snr.data$snr[match(full$scanid,snr.data$scanid)]
     }
    aseg.volume.data<-read.table(aseg.volume.file, strip.white=TRUE, header=TRUE)
    aseg.volume.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(aseg.volume.data$Measure.volume), split="/")), 2, as.character)
    aseg.volume.data<-aseg.volume.data[,c("bblid", "scanid", "SubCortGrayVol", "CortexVol", "CorticalWhiteMatterVol")]
    full$SubCortGrayVol<- aseg.volume.data$SubCortGrayVol[match(full$scanid,aseg.volume.data$scanid)]
    full$CortexVol<- aseg.volume.data$CortexVol[match(full$scanid,aseg.volume.data$scanid)]
    full$CorticalWhiteMatterVol<- aseg.volume.data$CorticalWhiteMatterVol[match(full$scanid,aseg.volume.data$scanid)]  

4) Read in thickness data and merge left and right thickness data into one file  
  
    thickness.data<-read.table(lh.thickness.file, header=TRUE, strip.white=TRUE)
    rh.thickness.data<-read.table(rh.thickness.file, header=TRUE, strip.white=TRUE)
    thickness.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(thickness.data$lh.aparc.thickness), split="/")), 2, as.character)
    rh.thickness.data[,c('bblid', 'scanid')]<-apply(do.call(rbind,strsplit(as.character(rh.thickness.data$rh.aparc.thickness), split="/")), 2, as.character)
    rh.thickness.data<-rh.thickness.data[,-1]
    thickness.data<-thickness.data[,-1]
    thickness.data<-merge(thickness.data, rh.thickness.data, all=TRUE,by=c("scanid","bblid"))
    rm('rh.thickness.data')  

5)  Flag thickness data based on ROI outliers > 2SD  

    lh.names<-grep('lh', names(thickness.data), value=TRUE)  
    rh.names<-sub('lh', 'rh', lh.names)  
    thickness.data$noutliers.thickness.rois<-rowSums(abs(scale(thickness.data[,c(lh.names, rh.names)]))> sdthresh)  

6)  Flag thickness data based on laterality  

`thickness.data$noutliers.lat.thickness.rois<-rowSums(abs(scale(	(thickness.data[,lh.names] - thickness.data[,rh.names])/(thickness.data[,lh.names] + thickness.data[,rh.names])	))> sdthresh)`  

7)  Merge the thickness outliers into the full data file  

    thickness.data<-thickness.data[,c('bblid', 'scanid', 'noutliers.thickness.rois', 'noutliers.lat.thickness.rois')]  
    full$noutliers.thickness.rois<- thickness.data$noutliers.thickness.rois[match(full$scanid,thickness.data$scanid)]  
    full$noutliers.lat.thickness.rois<- thickness.data$noutliers.lat.thickness.rois[match(full$scanid,thickness.data$scanid)]  

8)  Flag mean data (mean thickness, total surface area, Cortical volume, Subcortical gray matter, Cortical White matter) based on > 2 SD  

    flags<-names(full)[which(!names(full) %in% c('bblid', 'scanid'))]  
    mean.flags<-c('meanthickness', 'totalarea', "SubCortGrayVol", "CortexVol", "CorticalWhiteMatterVol")  
    full[,paste(mean.flags, 'outlier', sep="_")]<-as.numeric(abs(scale(full[,mean.flags]))>sdthresh)  

9)  Flag data based on cnr and snr > 2SD  

    full$cnr_outlier<-as.numeric(scale(full$cnr)<(-sdthresh))  
    full$snr_outlier<-as.numeric(scale(full$snr)<(-sdthresh))  

10)  Write the outlier file to /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.n2140.csv

**Notes:**  
  * For the ROI based measures we compute number of roi outliers for each subject then compute outliers across subjects for number of ROIs flagged.
  *  The measures that are flagged are based on comments here: http://saturn/wiki/index.php/QA



