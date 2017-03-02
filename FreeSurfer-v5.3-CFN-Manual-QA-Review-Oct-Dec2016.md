# **FreeSurfer v5.3 CFN Manual QA Review Oct-Dec 2016**

# Motivation:

In late October 2016 after running the FreeSurfer v5.3 CFN QA pipeline (detailed in wiki "FreeSurfer v5.3 CFN QA Pipeline"), 3 manual raters were assigned to go over the 436 FreeSurfer outputs that were flagged by FreeSurfer automatic QA, but passed the T1 QA (t1Exclude==0 in the data freeze folder). This was not in order to fix these scans and re-run, but rather in an attempt to gain more usable data after running the automated QA pipeline. The three raters (Prayosha Villa, Jason Black, and Kevin Seelaus) were asked to make a decision on if these scans in question should be ultimately excluded or included in analyses. 

***

# Manual Review QA Steps:

1) FreeSurfer scans to be manually rated were identified if they met BOTH of the following criteria:

  * If there is a 1 in any of the automatic QA flag columns for a subject (meanthickness_outlier, totalarea_outlier, SubCortGrayVol_outlier, CortexVol_outlier, CorticalWhiteMatterVol_outlier, cnr_outlier, snr_outlier, noutliers.thickness.rois_outlier, noutliers.lat.thickness.rois_outlier) in the FreeSurfer automatic QA file (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.go1.based.n2496.csv)  
  * The scan passed the T1 QA previously performed (Adon Rosen's T1 QA pipeline) (i.e. had T1Exclude==0 in the data freeze)  

2) Each rater was assigned about 145 scans (out of the 436 total flagged for manual review) to review manually. A csv file with the bblid/datexscanid for the assigned subjects was created for each rater and output with their initials (i.e. JB_snapshots.csv) in the directory:

  ` /data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview ` 

3) These FreeSurfer scans selected for manual review were transformed into "snapshots" (See: https://surfer.nmr.mgh.harvard.edu/fswiki/QATools) which are .html files that can be opened to examine FreeSurfer output images for quality. This was done using the following script:

  ` /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/GetSnapshotsQaManualReview.sh`

  This script does the following steps:  

     1. Sets up the appropriate FreeSurfer environment variables  

       export FREESURFER_HOME="/share/apps/freesurfer/5.3.0" 
       export SUBJECTS_DIR="/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53"    
       export QA_TOOLS="/data/joy/BBL/applications/QAtools_v1.1/"  

     2. Makes variables with the subject list for each rater  
 
       slist_PV="/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/PVManualQaList.csv"`  
       slist_JB="/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/JBManualQaList.csv"`  
       slist_KS="/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/KSManualQaList.csv"`  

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

  * **Note:** FreeSurfer and its utilities need to be in your path or this script will not run properly. You can type tksurfer on the command line to make sure it is available.
The script fsqc.sh will create a webpage with lateral and medial snapshots of pial surface reconstructions colored with cortical labels. To run the script, first source FreeSurfer’s environment variable $SUBJECTS_DIR to point to your subjects directory. 

5) After raters completed the aforementioned steps to review the assigned FreeSurfer images, they coded them one of the following manual QA ratings:
 
  * 0 = FreeSurfer data should be excluded from analysis
  * 1 = FreeSurfer data should be included in analysis  


# Manual QA Review Output:

Out of the 436 total scans flagged for manual review, --- were ultimately excluded from analysis after manual review, and --- were included in analyses. The manual review resulted therefore in going from --% of the sample being excluded, to --% of the sample being excluded, gaining us a total of --- more scans to be included in analyses. 

* meanthickness_outlier-    
* totalarea_outlier-    
* SubCortGrayVol_outlier-   
* CortexVol_outlier-  
* CorticalWhiteMatterVol_outlier-   
* cnr_outlier-  
* snr_outlier-   
* noutliers.thickness.rois_outlier-  
* noutliers.lat.thickness.rois_outlier-   
* failed_freesurfer- 4 

These exclusions are reflected in the ------ csv in the following path: --------

  * Data dictionary for the columns:
    * 
    * 
    * 





