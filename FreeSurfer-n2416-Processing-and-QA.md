# **Processing FreeSurfer on CFN for the n2416 Dataset**

# Motivation:

To process FreeSurfer v5.3 for all the n2416 dataset on CFN and subsequently to run FreeSurfer automatic QA pipeline, and perform FreeSurfer Manual QA Review on all flagged images.  

As of May 2017, FreeSurfer v5.3 was processed for two GO study sub-samples- the n1601 and the n2416. The n2416 is inclusive of the n1601, and simply added new subjects, increasing the sample size. The following wiki will also detail how FreeSurfer processing and QA for the n1601 vs the n2416 is similar or different.  

# FreeSurfer Processing:

* FreeSurfer v5.3 was run on all n2416 subjects on CFN. 
* Please see wiki under pncReproc2015Scripts repository entitled [FreeSurfer v5.3 CFN Processing Pipeline Overview](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline-Overview) for a detailed description of the processing pipeline to run FreeSurfer v5.3. 

**n1601 vs n2416 FreeSurfer processing:** 

The n1601 processing steps and scripts detailed in the Pipeline Overview wiki mentioned above, are the same steps and scripts used for the n2416. All n1601 subjects were processed through FreeSurfer first, then after the acquisition of the n2416 sample, those subjects that did not have FreeSurfer run on them in the n1601 batch had FreeSurfer run on them. The script that is run to process FreeSurfer, will skip over any subjects who have already been processed with FreeSurfer. Because of this, none of the n1601 subjects were reprocessed through FreeSurfer in the subsequent run for the n2416.    

# Automatic FreeSurfer QA:

* FreeSurfer Automatic QA was run on n2412 subjects on CFN (4 subjects failed FreeSurfer). 
* Please see wiki under pncReproc2015Scripts repository entitled [FreeSurfer v5.3 CFN Automatic QA Pipeline Overview](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Automatic-QA-Pipeline-Overview) for a detailed description of the QA pipeline for FreeSurfer v5.3.   

**n1601 vs n2416 FreeSurfer Automatic QA:** 

The n1601 automatic QA steps and scripts detailed in the Automatic QA Pipeline Overview wiki mentioned above, are the same steps and scripts used for the n2416. The script that runs the automatic QA pipeline is passed a subject list and subject number (i.e. n1601 or n2416) which determines the sample and naming convention which will be included in the QA process and output. In this way, in the output directory (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3) there is QA output for both the n1601 and n2416 separately. Note, although the automatic QA pipelines for the n1601 and n2416 differ in the sense that the QA is processed using different samples, the standard deviation cut-offs used to determine if a subject's FreeSurfer data is an outlier or not will not change as the SD cut-offs are calculated only on n1601 data that did not have a T1 average manual rating of 0, and then applied to the full sample.   

The subject list used for n2416 was:  
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_freesurfer53_qa_run_list_n2416.txt  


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

In May 2017, after running the FreeSurfer v5.3 CFN QA pipeline (detailed in wiki [FreeSurfer v5.3 CFN Automatic QA Pipeline Overview](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Automatic-QA-Pipeline-Overview)) on all n2416 subjects, 2 manual raters were assigned to go over the 180 FreeSurfer outputs that were flagged by FreeSurfer automatic QA (fsFlag==1 in /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/auto.qa.summary.flags.go1.based.n2416.csv). These 180 subjects were those flagged from the n2416 sample only (those in n2416 but NOT in n1601), since the n1601 flagged subjects had been previously manually reviewed. This manual review process was done not in order to fix these scans and re-run, but rather in an attempt to gain more usable data after running the automated QA pipeline. The two raters (Jason Blake and Kevin Seelaus) were asked to make a decision on if these scans in question should be ultimately excluded or included in analyses. 

**n1601 vs n2416 FreeSurfer processing:**  

See the [n1610 Manual QA wiki](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Manual-QA-Review-n1601) for Manual QA process for n1601. Note that this is a different process than was done for the n2416, as the Snapshots process that is detailed for n1601 Manual QA returned unresolved technical difficulties when attempting to run for the n2416. This is most likely due to updates in X11 and Mac operating systems, however an older process for Manual QA was instead implemented for the n2416 in interest of time.  


***

# Manual Review QA Steps:


1) FreeSurfer scans to be manually rated were identified if they met the following criteria:

  If there is a 1 in any of the following automatic QA flag columns for a subject:   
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

2) Each rater was assigned 90 scans (out of the 180 total flagged (from n2416 subjects not in n1601) for manual review) to review manually. A csv file with the bblid/datexscanid for the assigned subjects was created for each rater and output with their initials (i.e. JBManualQaList_n2416.csv) in the directory:

  ` /data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview ` 

3) These FreeSurfer scans selected for manual review were opened using tkmedit (See: [tkmedit FS wiki](https://surfer.nmr.mgh.harvard.edu/fswiki/tkmedit)) which is a command to open a viewer to examine FreeSurfer output images for quality. This was done by running the following steps:  


a. Sets up the appropriate FreeSurfer environment variables  

        export FREESURFER_HOME="/share/apps/freesurfer/5.3.0"   
        export PERL5LIB="/share/apps/freesurfer/5.3.0/mni/lib/perl5/5.8.5"  
b. Create a variable for each bblid's subject specific subject directory  
 
`export SUBJECTS_DIR="/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]"`   

c. Open the image with pial surfaces loaded in tkmedit   

`tkmedit datexscanid T1.mgz lh.pial -aux-surface rh.pial`  


### Viewing and Assessing Images for Quality Assurance:

  1. After opening the tkmedit image the raters assessed the quality of the image by assessing the following things:  
      * Poor segmentation of white matter surface. Pial surface extends past gray matter surface  
      * Gray matter surface captures skull  
      * Poor segmentation of lobes (common in temporal pole)  
      * Pial surfaces not following gray and white matter as they should  

5) After raters completed the aforementioned steps to review the assigned FreeSurfer images, they output a fsReviewExclude manual rating and notes as to why that rating was given in /data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/n2416_FsManualQaReview.csv. fsReviewExlude 0=included in analyses, 1=excluded from analysis.  

# Manual QA Review Output:

Out of the 180 total scans flagged for manual review from those subjects in n2416 but not in n1601 (n=815), 56 were ultimately excluded from analysis after manual review, and 124 were included in analyses. In combination with AverageManualRating (exclude from FsFinalExclude if AverageManualRating is 0), this leaves a total sample of 2,278 scans included, and 138 scans excluded from the n2416 analyses (from the full n2416, regardless of if subjects were included in the n1601 or not).  

These exclusions are reflected in this csv /data/joy/BBL/studies/pnc/n2416_dataFreeze/neuroimaging/t1struct/n2416_t1QaData_20170516.csv  

  * Data dictionary for FreeSurfer columns is in the /data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/t1QADataDictionary_v2-20170403.txt file:
    * fsFlag = A binary flag indicating if a subject's data was "flagged" for manual review by the FreeSurfer Automatic QA pipeline (1=flagged for manual review, 0=not flagged by manual review) MQ (20161215)  
    * fsReviewExclude = A binary flag indicating if the subject's data was excluded based on manual review by either Kevin Seelaus, Jason Blake, or Prayosha Villa. Only images which were flagged by FS Automatic QA (noted in fsFlag column) were reviewed manually (0=reviewed manually and ultimately included, 1=reviewed manually and ultimately excluded, NA= not reviewed manually) MQ (20161215)
    * fsFinalExclude = A binary flag indicating if the subject's data is excluded or not, this is a combination of the averageManualRating column and the fsReviewExclude column (0=included by both fsReviewExclude and averageManualRating; 1=excluded by either fsReviewExclude or averageManualRating) MQ (20170515)  
