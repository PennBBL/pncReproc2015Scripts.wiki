# **FreeSurfer v5.3 CFN Manual QA Review November 2016**

# Motivation:

In late October/November 2016 after running the FreeSurfer v5.3 CFN QA pipeline (detailed in wiki "FreeSurfer v5.3 CFN QA Pipeline"), 3 manual raters were assigned to go over the FreeSurfer outputs that were flagged by ---- but not -----. This was not in order to fix these scans and re-run, but rather in an attempt to gain more usable data after running the automated QA pipeline which excluded about ----% of the sample. The three raters (Prayosha Villa, Jason Black, and Kevin Seelaus) were asked to make a decision on if these scans in question should be ultimately excluded or included in analyses. 

# Manual Review QA Steps:

1) FreeSurfer scans to be manually rated were identified based on the following criteria:

  *


2) The raters were trained by Megan Quarmley and Lauren Beard to perform the following steps to manually review each FreeSurfer scan.

 * 
 * 
 * 

3) Each rater was given about 145 scans (out of the --- total flagged for manual review) to review manually and code 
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





