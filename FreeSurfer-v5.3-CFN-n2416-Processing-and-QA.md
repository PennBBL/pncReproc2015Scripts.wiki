# **Processing FreeSurfer on CFN for the n2416 Dataset**

# Motivation:

To process FreeSurfer v5.3 for all the n2416 dataset on CFN and subsequently to run FreeSurfer automatic QA pipeline, and perform FreeSurfer Manual QA Review on all flagged images.

# FreeSurfer Processing:

* FreeSurfer v5.3 was run on all n2416 subjects on CFN. 
* Please see wiki under pncReproc2015Scripts repository entitled "FreeSurfer v5.3 CFN Processing Pipeline Overview" (https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline-Overview) for a detailed description of the processing pipeline to run FreeSurfer v5.3. This pipeline and the scripts detailed within it are the same as previous iterations of FreeSurfer v5.3 processing on CFN.


# Automatic FreeSurfer QA:

* FreeSurfer Automatic QA was run on n2412 subjects on CFN (4 subjects failed FreeSurfer **Note:** these are the same 4 subjects that failed previous FS iterations). 
* Please see wiki under pncReproc2015Scripts repository entitled "FreeSurfer v5.3 CFN QA Pipeline Overview" (https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-QA-Pipeline-Overview) for a detailed description of the QA pipeline for FreeSurfer v5.3. 
* This pipeline and the scripts detailed within it are the same as previous iterations of FreeSurfer QA processing on CFN except for the following differences:
   *  The subject list used is:  
    `/data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_freesurfer53_qa_run_list_n2416.txt`

### Paths for all output from the QA pipeline:  
 * Aseg stats 
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aseg.stats/n2416_aseg.stats.volume.csv
 * Mean thickness and total area  
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/n2416_bilateral.meanthickness.totalarea.csv
 * Left hemisphere thickness 
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/n2416_lh.aparc.stats.thickness.csv
 * Right hemisphere thickness 
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/n2416_rh.aparc.stats.thickness.csv
 * Left hemisphere volume 
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/n2416_lh.aparc.stats.volume.csv
 * Right hemisphere volume 
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/n2416_rh.aparc.stats.volume.csv  
 * Left hemisphere area 
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/n2416_lh.aparc.stats.area.csv
 * Right hemisphere area 
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/n2416_rh.aparc.stats.area.csv
 * Euler number data
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/n2416_euler_number.csv
 * CNR data
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/n2416_cnr_buckner.csv
 * CNR csv (subject specific)
    * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_cnr.txt
 * Left hemisphere Euler number csv (subject specific)
    * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_lh_euler.txt
 * Right hemisphere Euler number csv (subject specific)
    * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_rh_euler.txt  
 * Overall data (mean thickness, cnr, snr, total area, cortical and subcortical volume, and outliers)   
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.go1.based.n2416.csv  
 * CNR and euler number flags csv    
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr_euler_flags_go1_based_n2416.csv  
 * SNR csv   
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/n2416_snr.txt  
 * Summary csv of outliers and if subject is ultimately flagged for manual review or not    
    * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/auto.qa.summary.flags.go1.based.n2416.csv  

# Manual FreeSurfer QA Review:  

# Motivation:

See the [n1610 Manual QA wiki](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Manual-QA-Review-n1601) for Manual QA process for n1601, note that this is a different process than was done for the n2416 as the Snapshots process that is detailed for n1601 Manual QA returned unresolved technical difficulties when attempting to run for the n2416. This is most likely due to updates in X11 and Mac operating systems, however an older process for Manual QA was instead implemented for the n2416 in interest of time. 

In May 2017 after running the FreeSurfer v5.3 CFN QA pipeline (detailed in wiki "FreeSurfer v5.3 CFN QA Pipeline") on all n2416 subjects, 2 manual raters were assigned to go over the ## FreeSurfer outputs that were flagged by FreeSurfer automatic QA (fsFlag==1 in the data freeze folder). This was not in order to fix these scans and re-run, but rather in an attempt to gain more usable data after running the automated QA pipeline. The two raters (Jason Blake and Kevin Seelaus) were asked to make a decision on if these scans in question should be ultimately excluded or included in analyses. 

***

# Manual Review QA Steps:

1) FreeSurfer scans to be manually rated were identified if they met the following criteria:

  * If there is a 1 in any of the following automatic QA flag columns for a subject:     
       * meanthickness_outlier     
       * totalarea_outlier  
       * SubCortGrayVol_outlier  
       * CortexVol_outlier   
       * CorticalWhiteMatterVol_outlier   
       * snr_outlier   
       * noutliers.thickness.rois_outlier   
       * noutliers.lat.thickness.rois_outlier   
       * graycsf_flag    
       * graywhite_flag   
       * euler_flag    

in the FreeSurfer automatic QA summary file (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/auto.qa.summary.flags.go1.based.n2416.csv)   


2) Each rater was assigned approximately 145 scans (out of the 437 total flagged for manual review) to review manually. A csv file with the bblid/datexscanid for the assigned subjects was created for each rater and output with their initials (i.e. JB_snapshots.csv) in the directory:

  ` /data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview ` 

3) These FreeSurfer scans selected for manual review were transformed into "snapshots" (See: https://surfer.nmr.mgh.harvard.edu/fswiki/QATools) which are .html files that can be opened to examine FreeSurfer output images for quality. This was done using the following script:

  ` /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/GetSnapshotsQaManualReview.sh`

  This script does the following steps:  

1. Sets up the appropriate FreeSurfer environment variables  

       export FREESURFER_HOME="/share/apps/freesurfer/5.3.0" 
       export SUBJECTS_DIR="/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53"    
       export QA_TOOLS="/data/joy/BBL/applications/QAtools_v1.1/"  

 2. Makes variables with the subject list for each rater  
 
        slist_PV="/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/PVManualQaList.csv"    
        slist_JB="/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/JBManualQaList.csv"    
        slist_KS="/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/KSManualQaList.csv"    

3. For each rater (JB, PV, then KS) it then creates and outputs the snapshots for each subject assigned to that rater into a subject specific html file in the rater's directory (within /data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview)(only one rater process shown to save space here):  

       #Loops through the subject list for that rater     
       for i in `cat $slist_PV`; do   
       #Create a variable with gets the bblid and datexscanid for each subject iteration  
       bblid=`echo $i | cut -d "/" -f 1`;  
       datexscanid=`echo $i | cut -d "/" -f 2`;  
  
       #create a variable that gets the subject specific (bblid specific) subjects dir for that subject   
       export SUBJECTS_DIR="/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/"$bblid   
  
       #run the script to output a snapshot html file in each rater's directory, each firefox file will be named with the bblid and datexscanid    
       echo "$QA_TOOLS/recon_checker -s $datexscanid -snaps-out "/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/PV_snapshots/"$bblid"_"$datexscanid".html" -snaps-only -snaps-overwrite"    
  
       done  

  * **Note:** When taking snapshots, the tkmedit and tksurfer windows that appear can't be blocked by other windows, and the screensaver can't be activated while these scripts are running. Otherwise, the script will take snapshots of the screensaver or the interfering windows.  

4) The .html files for each FreeSurfer scan were output by this script into directories specific to each rater.

 * Example directory: 

  `/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/JB_snapshots`  
 * Example snapshot:  

  `/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/JB_snapshots/99991_*x6217.html`  

5) The raters were trained by Megan Quarmley and Lauren Beard utilizing the "**External Surface Method**" written by Derrek Hibar, Neda Jahanshad, Roberto Toro, Jerod Rasmussen, Theo van Erp, Esther Walton, Stefan Ehrlich (last updated May 4, 2014). This protocol was developed for several ENIGMA working groups utilizing FreeSurfer. (See: http://enigma.usc.edu/protocols/imaging-protocols/)

### Viewing and Assessing Snapshots for Quality Assurance:

  1. To view a snapshot file, cd into the directory that contains the .html snapshot file.
  2. Type in the command line the following (example snapshot used here):  

       ` firefox 99991_*x6217.html & `

  3. This will bring up a web page in Firefox that is titled "Subject Index". Click the link with the subject ID of the subject you wish to view the snapshots for. You will then see a page with several image panels.  

  4. Review each image panel (focusing on the final row of the html page) assessing the following things: 
      * Check that all lobes are present, especially the ventral part of the temporal lobe
      * It's best to focus on the external parcellations (being those in the final row of the html file). surfs/asegs are more difficult to read and often result in false flagging, whereas the external parcellations should be more clearly readable.
      * Check for correct color labeling of a region, as well as reasonable shape (not being too large/small, missing chunks, etc).  
          *  Color Region Key:
http://episurg.pbworks.com/w/page/104391043/Mapping%20Electrodes%20to%20Atlases

5) After raters completed the aforementioned steps to review the assigned FreeSurfer images, they coded them one of the following manual QA ratings:
 
  * 0 = FreeSurfer data should be excluded from analysis
  * 1 = FreeSurfer data should be included in analysis  


# Manual QA Review Output:

Out of the 437 total scans flagged for manual review, 41 were ultimately excluded from analysis after manual review, and 396 were included in analyses. In combination with AverageManualRating (exclude from FsFinalExclude if AverageManualRating is 0), this leaves a total sample of 1,526 scans included, and 75 scans excluded from the n1601 analyses.

These exclusions are reflected in this csv /data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1601_t1QaData_20170306.csv

  * Data dictionary for FreeSurfer columns in the t1QADataDictionary_v2-20170403.txt file in that same directory:
    * fsFlag = A binary flag indicating if a subject's data was "flagged" for manual review by the FreeSurfer Automatic QA pipeline (1=flagged for manual review, 0=not flagged by manual review) MQ (20161215)  
    * fsReviewExclude = A binary flag indicating if the subject's data was excluded based on manual review by either Kevin Seelaus, Jason Blake, or Prayosha Villa. Only images which were flagged by FS Automatic QA (noted in fsFlag column) were reviewed manually (0=reviewed manually and ultimately included, 1=reviewed manually and ultimately excluded, NA= not reviewed manually) MQ (20161215)
    * fsFinalExclude = A binary flag indicating if the subject's data is excluded or not, this is a combination of the averageManualRating column and the fsReviewExclude column (0=included by both fsReviewExclude and averageManualRating; 1=excluded by either fsReviewExclude or averageManualRating) MQ (20170515)
