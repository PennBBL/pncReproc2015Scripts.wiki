# **Processing FreeSurfer on CFN for the n2416 Dataset**

# Motivation:

To process FreeSurfer v5.3 for all the n2416 dataset on CFN and subsequently to run FreeSurfer automatic QA pipeline, and perform FreeSurfer Manual QA Review on all flagged images.

# FreeSurfer Processing:

* FreeSurfer v5.3 was run on all n2416 subjects on CFN. 
* Please see wiki under pncReproc2015Scripts repository entitled "FreeSurfer v5.3 CFN Processing Pipeline" (https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline) for a detailed description of the processing pipeline to run FreeSurfer v5.3. This pipeline and the scripts detailed within it are the same as previous iterations of FreeSurfer v5.3 processing on CFN.


# Automatic FreeSurfer QA:

* FreeSurfer Automatic QA was run on n2412 subjects on CFN (4 subjects failed FreeSurfer [Note: these are the same 4 subjects that failed previous FS iterations]). 
* Please see wiki under pncReproc2015Scripts repository entitled "FreeSurfer v5.3 CFN QA Pipeline" (https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-QA-Pipeline) for a detailed description of the QA pipeline for FreeSurfer v5.3. 
* This pipeline and the scripts detailed within it are the same as previous iterations of FreeSurfer QA processing on CFN except for the following differences:
   *  The subject list used is:  
    `/data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_freesurfer53_qa_run_list_n2416.txt`
   *  The output files directs to:  
     `/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416`  

### Paths for all output from the QA pipeline:  
 * Aseg stats 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/aseg.stats/aseg.stats.volume.csv
 * Mean thickness and total area  
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/aparc.stats/bilateral.meanthickness.totalarea.csv
 * Left hemisphere thickness 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/aparc.stats/lh.aparc.stats.thickness.csv
 * Right hemisphere thickness 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/aparc.stats/rh.aparc.stats.thickness.csv
 * Left hemisphere volume 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/aparc.stats/lh.aparc.stats.volume.csv
 * Right hemisphere volume 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/aparc.stats/rh.aparc.stats.volume.csv  
 * Left hemisphere area 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/aparc.stats/lh.aparc.stats.area.csv
 * Right hemisphere area 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/aparc.stats/rh.aparc.stats.area.csv
 * Euler number data
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/cnr/euler_number.csv
 * CNR data
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/cnr/cnr_buckner.csv
 * CNR csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_cnr.txt
 * Left hemisphere Euler number csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_lh_euler.txt
 * Right hemisphere Euler number csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_rh_euler.txt  
 * Overall data (mean thickness, cnr, snr, total area, cortical and subcortical volume, and outliers) 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/all.flags.go1.based.n2416.csv
 * Correlation matrix of cnr and euler numbers  
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/n2416/go1_go2_go3_fs53_cnr_euler_correlation_table.csv  
 * Correlation matrix of cnr/euler numbers and auto qa
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/n2416/go1_go2_go3_fs53_cnr_euler_autoqa_correlation_table.csv  
 * Plots of cnr and euler number distributions  
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/n2416/go1_go2_go3_fs53_cnr_euler_distribution_plots.pdf  
 * CNR and euler number flags csv  
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/cnr_euler_flags_n2416.csv  
 * SNR csv 
   * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/n2416/cnr/snr.txt

# Manual FreeSurfer QA Review:  
