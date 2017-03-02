# **FreeSurfer v5.3 CFN Manual QA Review Oct-Dec 2016**

# Motivation:

In late October 2016 after running the FreeSurfer v5.3 CFN QA pipeline (detailed in wiki "FreeSurfer v5.3 CFN QA Pipeline"), 3 manual raters were assigned to go over the 436 FreeSurfer outputs that were flagged by ---- but not -----. This was not in order to fix these scans and re-run, but rather in an attempt to gain more usable data after running the automated QA pipeline which excluded about ----% of the sample. The three raters (Prayosha Villa, Jason Black, and Kevin Seelaus) were asked to make a decision on if these scans in question should be ultimately excluded or included in analyses. 

***

# Manual Review QA Steps:

1) FreeSurfer scans to be manually rated were identified based on the following criteria:

  *

2) Each rater was given about 145 scans (out of the 436 total flagged for manual review) to review manually.

3) These FreeSurfer scans selected for manual review were transformed into "snapshots" (See: ---) which are .html files that can be opened to examine FreeSurfer output images for quality. This was done using the following script:

  * HOW DO I MAKE A SNAPSHOT

4) The .html files for each FreeSurfer scan were output by this script into directories specific to each rater.

 * Example directory: 

  `/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/JB_snapshots`  
 * Example snapshot:  

  `/data/joy/BBL/projects/pncReproc2015/freesurfer/FsQaManualReview/JB_snapshots/99991_*x6217.html`  

5) The raters were trained by Megan Quarmley and Lauren Beard utilizing the "External Surface Method" written by Derrek Hibar, Neda Jahanshad, Roberto Toro, Jerod Rasmussen, Theo van Erp, Esther Walton, Stefan Ehrlich (last updated May 4, 2014). This protocol was developed for several ENIGMA working groups utilizing FreeSurfer. (See: http://enigma.usc.edu/protocols/imaging-protocols/)

###The External Surface Method:

* Download the script fsqc.sh: enigma.ini.usc.edu/wp-content/uploads/CORTEX/fsqc.sh
  ** Note: FreeSurfer and its utilities need to be in your path or this script will not run properly. You can type tksurfer on the command line to make sure it is available.

The script fsqc.sh will create a webpage with lateral and medial snapshots of pial surface reconstructions colored with cortical labels. Clicking on the images will display a larger version. To run the script, first source FreeSurfer’s environment variable $SUBJECTS_DIR to point to your subjects directory. 
Next create a directory to contain the snapshots (.tif image files), here we will call it fsqcdir/. Change the working directory to fsqcdir and run the fsqc.sh script from there:
cd fsqcdir
source /enigma/Parent_Folder/scripts/fsqc.sh
This script will call `tksurfer` in a loop for each subject and output a series of 4 images (.tif) files for each subject. It will also create a website called index.html so that you can easily view the images. You can open the index.html file in any browser, just make sure all of the .tif files are in the same folder if you decide to move the index.html file to a different location (like a local computer). If you are in a Linux environment you should be able to just type on the command line:
#while in the output fsqcdir output folder
firefox index.html  

These are examples of successful reconstructions:

Make sure to:
•	Check that all lobes are present, especially the ventral part of the temporal lobe
•	Check that labels positions are not different from the general case
Here is an example of a poor labeling:

If cortical labels are bad:
•	Open the data file CorticalMeasuresENIGMA_ThickAvg.csv and CorticalMeasuresENIGMA_SurfAvg.csv in Excel
•	Mark poorly segmented cortical regions with "NA" (without the quotes) in BOTH CSV files
•	If the whole subject is poorly segmented (like in the example) you can delete the subject's row from the data files or mark all of the entries in a subject's row with "NA".
•	Make sure to save the files back in CSV format!

 * 
 * 
 * 

5) Raters used the aforementioned steps to review the assigned FreeSurfer images and coded them one of the following manual QA ratings:
 
  * 0 = FreeSurfer data should be excluded from analysis
  * 1 = FreeSurfer data should be included in analysis  


# Manual QA Review Output:

Out of the --- total scans flagged for manual review, --- were ultimately excluded from analysis after manual review, and --- were included in analyses. The manual review resulted therefore in going from --% of the sample being excluded, to --% of the sample being excluded, gaining us a total of --- more scans to be included in analyses. 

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





