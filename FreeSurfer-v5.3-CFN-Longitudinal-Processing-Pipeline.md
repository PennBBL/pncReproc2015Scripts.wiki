# **Reprocessing FS Longitudinal on CFN with v5.3**

# Motivation:

In order to obtain longitudinal comparative data, GO1, GO2, and Go3 data were processed through FreeSurfer cross-sectional v5.3 then through the longitudinal pipeline.  

For more information see the FreeSurfer Wiki at: [FreeSurfer Longitudinal Wiki](https://surfer.nmr.mgh.harvard.edu/fswiki/LongitudinalProcessing)

### Scripts Overview:

* wrapper script step 1: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/fs_longitudinal_step1_wrapper.sh   
  calls: 
  * /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/fs_longitudinal_2tps.sh  
  * /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/fs_longitudinal_3tps.sh

* wrapper script step 2: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/fs_longitudinal_step2_wrapper.sh   
  * calls: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/fs_longitudinal_step2_submit.sh  

# Output:

 * FreeSurfer data for each subject (mri, stats, surf, label)
    * /data/joy/BBL/projects/pncReproc2015/freesurferLongitudinal/[bblid]_[datexscanid]
 * FreeSurfer averaged template for each subject  
    * /data/joy/BBL/projects/pncReproc2015/freesurferLongitudinal/[bblid].long  
 * FreeSurfer longitudinal data for each subject/timepoint  
    * /data/joy/BBL/projects/pncReproc2015/freesurferLongitudinal/[bblid]_[datexscanid].long.[bblid].long  
 * Log files (.o and .e) for each subject  
    * /data/joy/BBL/projects/pncReproc2015/freesurferLongitudinal/logs/  

***

# FreeSurfer Longitudinal Average Subject Template Creation:  

### Set necessary variables and submit the script to create average templates  

**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/fs_longitudinal_step1_wrapper.sh  

**Requires:**  
  * FreeSurfer environment variables  

        export FREESURFER_HOME="/share/apps/freesurfer/5.3.0"  
        export PERL5LIB="/share/apps/freesurfer/5.3.0/mni/lib/perl5/5.8.5"  

  * FreeSurfer subject list to be processed (slist)  
    `slist=$(cat /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs_longitudinal_fail_rerun_list_05_19_16.csv)`  
  * Full path to log files (logs)  
     `logs=/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/logs`  
  * Full path to scripts (scriptsDir)  
     `scriptsDir=/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal`  

**Output:**  

 * FreeSurfer averaged template for each subject  
    * /data/joy/BBL/projects/pncReproc2015/freesurferLongitudinal/[bblid].long  

**Steps:**  

1)  loops through each subject, and creates variables for the bblid (bblid), the subject specific directory (SUBJECTS_DIR), a temporary id which is the bblid with ".long" appended (tmpid), and the number of timepoints for each subject (datexscanid's for each bblid)     

        #for every subject in the subjects folder  
        for i in $slist; do  
	        #export SUBJECTS_DIR=$i  
	        #bblid=`echo $i | cut -d "/" -f 11`  
	        bblid=`echo $i`  
	        export SUBJECTS_DIR=`ls -d /data/joy/BBL/studies/pnc/processedData/structural/freesurferLongitudinal/fsData/$bblid`	  
	        tmpid=`echo $bblid".long"`  
	        timepoint_count=`find $SUBJECTS_DIR/*x* | wc -l`  

2) if there are two timepoints for the bblid, then create variables for each timepoint (subjid1 and subjid2) and then submit the script to run freesurfer longitudinal for two timepoints  

        if [ $timepoint_count == 2 ]; then  
                                        
            subjid1=`find -P $SUBJECTS_DIR/*x* -maxdepth 0 | head -n 1 | cut -d "/" -f 12`  
            subjid2=`find -P $SUBJECTS_DIR/*x* -maxdepth 0 | head -n 2 | tail -1 | cut -d "/" -f 12`  
            qsub -V -e $logs -o $logs -q all.q -S /bin/bash $scriptsDir/fs_longitudinal_2tps.sh $subjid1 $subjid2 $tmpid $SUBJECTS_DIR  

3) if there are three timepoints for the bblid, then create variables for each timepoint (subjid1, subjid2, subjid3) and then submit the script to run freesurfer longitudinal for three timepoints  

        elif [ $timepoint_count == 3 ]; then  
                                             
            subjid1=`find -P $SUBJECTS_DIR/*x* -maxdepth 0 | head -n 1 | cut -d "/" -f 12`  
            subjid2=`find -P $SUBJECTS_DIR/*x* -maxdepth 0 | head -n 2 | tail -1 | cut -d "/" -f 12`  
            subjid3=`find -P $SUBJECTS_DIR/*x* -maxdepth 0 | tail -1 | cut -d "/" -f 12`  
            qsub -V -e $logs -o $logs -q all.q -S /bin/bash $scriptsDir/fs_longitudinal_3tps.sh $subjid1 $subjid2 $subjid3 $tmpid $SUBJECTS_DIR  
        fi  
        done   

### Create Average Templates  

**Scripts:**   

* /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/fs_longitudinal_2tps.sh  
* /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/fs_longitudinal_3tps.sh  


**Requires:**  
  * FreeSurfer environment variables  

        export FREESURFER_HOME="/share/apps/freesurfer/5.3.0"  
        export PERL5LIB="/share/apps/freesurfer/5.3.0/mni/lib/perl5/5.8.5"  

  * The FreeSurfer step1 wrapper script detailed above to be run to pass variables to these scripts

**Steps:**  

1)  creates variables for each subject id (timepoint) passed to the script, the bblid.long id (tmpid), and the full path to the subject specific subject's directory (SUBJECTS_DIR)  

        subjid1=$1  
        subjid2=$2  
        tmpid=$3  
        SUBJECTS_DIR=$4  

2) Run the FreeSurfer longitudinal recon all first step to create the average subject template (note this example is for two timepoints, three timepoints would simply add another -tp $subjid3 to the code)   

        recon-all -base $tmpid -tp $subjid1 -tp $subjid2 -all  


***

# FreeSurfer Longitudinal Run for each Timepoint:  

### Set necessary variables and submit the script to run longitudinal FreeSurfer  

**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/fs_longitudinal_step2_wrapper.sh  

**Requires:**  
  * FreeSurfer environment variables  

        export FREESURFER_HOME="/share/apps/freesurfer/5.3.0"  
        export PERL5LIB="/share/apps/freesurfer/5.3.0/mni/lib/perl5/5.8.5"  

  * FreeSurfer subject list to be processed (slist)  
    `slist=$(cat /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs_longitudinal_fail_rerun_list_05_19_16.csv)`  
  * Full path to log files (logs)  
     `logs=/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/logs`  
  * Full path to scripts (scriptsDir)  
     `scriptsDir=/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal`  

  * Longitudinal average template creation scripts run above  

**Output:**  

 * FreeSurfer longitudinal data for each subject/timepoint  
    * /data/joy/BBL/projects/pncReproc2015/freesurferLongitudinal/[bblid]_[datexscanid].long.[bblid].long  

**Steps:**  

1)  loops through each subject, and creates variables for the bblid (bblid), the subject specific directory (SUBJECTS_DIR), and a temporary id which is the bblid with ".long" appended (tmpid)  

        #for every subject in the subjects folder  
        for i in $slist; do  
                #export SUBJECTS_DIR=$i  
                #bblid=`echo $i | cut -d "/" -f 11`  
	        bblid=`echo $i`  
	        export SUBJECTS_DIR=`ls -d /data/joy/BBL/studies/pnc/processedData/structural/freesurferLongitudinal/fsData/$bblid`	  
	        templateid=`echo $bblid".long"`  

2) for each subject timepoint in the subject's directory, create a variable for the subject id and submit the script to run the longitudinal process for that subject timepoint   

       for j in $SUBJECTS_DIR/*x*; do  
	        subjid=`echo $j | cut -d "/" -f 12`  
	        qsub -V -e $logs -o $logs -q all.q -S /bin/bash $scriptsDir/fs_longitudinal_step2_submit.sh $subjid $templateid $SUBJECTS_DIR  
	        	        	          
       done  
       done  


### Run Longitudinal FreeSurfer

**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/fs_longitudinal_step2_submit.sh  

**Requires:**  
  * FreeSurfer environment variables  

        export FREESURFER_HOME="/share/apps/freesurfer/5.3.0"  
        export PERL5LIB="/share/apps/freesurfer/5.3.0/mni/lib/perl5/5.8.5"  

  * The FreeSurfer step2 wrapper script detailed above to be run to pass variables to this scripts

**Steps:**  

1) creates variables for the subject id (timepoint) passed to the script, the bblid.long id (tmpid), and the full path to the subject specific subject's directory (SUBJECTS_DIR)  

        subjid=$1    
        tmpid=$2    
        SUBJECTS_DIR=$3    


2) move into the subject directory 

`cd $SUBJECTS_DIR`  

3) Run the FreeSurfer longitudinal recon all second step to compare each timepoint to the average subject template longitudinally  

`recon-all -long $subjid $templateid -all`    


  