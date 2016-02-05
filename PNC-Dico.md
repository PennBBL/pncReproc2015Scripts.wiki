# How Dico'ed images for PNC ASL, iDemo, frac2back, and restbold were created 

General Overview: Distortion correction is applied to images in order to address issues with areas of the brain near cavity's such as the frontal orbital areas. The proximity to the air creates some issues with the raw images. Applying distortion correction seeks to correct these issues. In order to apply the distortion correction a B0 map must first be created, and then the B0 map will be applied to the modality of choice. 

##1.) Create the B0 Maps**

To Execute Creation of B0 Maps for all PNC subjects:

    for i in 0{0..9} {10..87} ; do 
      qsub /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/runB0Calc.sh ${i} ; 
    done

Explanation of execution: the script _runB0Calc.sh_ is a job submission wrapper for dico_b0calc_v4_afgr.sh which is expanded upon in section 1.1, runB0Calc.sh requires a two digit input which points the script to a csv file with a list of BBLID's, SCANID's, and Date of Scans. an example of what one of these csv's contains can be found below.

Example:

    100031,3818,20100918  
    100050,8309,20130810  
    100056,4008,20101023   
    100088,6853,20120514   
    100088,8463,20130830  

Script Brief:

_runB0Calc.sh_ does several tasks performs several tasks in preparation for the _dico_b0calc_v4_afgr.sh_ script in order these are 

  1.) convert the raw T1 to RPI orientation - this is performed with melliots forceRPI.sh script, to ensure that both the extracted and raw image are in the correct orientation  
  2.) Create the output directory, every subject regardless of if the magnitude and phase images were acquired had a output directory created for them  

After these are completed _runB0Calc.sh_ then calls _dico_b0calc_v4_afgr.sh_ which creates the output B0 maps.




### 1.1) dicoB0calc_v4_afgr.sh ###

To execute the creation of a individual subjects B0 maps:

    dico_b0calc_v4_afgr.sh \		
    /data/joy/BBL/studies/pnc/processedData/b0map/99991/20111222x6217 \		
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/B0MAP_S006/ \		
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/B0MAP_S007/ \		
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/mprage/99991_20111222x6217_t1.nii.gz \		
    /data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/99991/20111222x6217/ExtractedBrain0N4.nii.gz

**(Note that this script requires no flags)

Explanation of Execution: dico_b0calc_v4_afgr.sh is a script which creates the output rps maps for each subject, a rps map is a distortion map in radians per seconds. dico_b0calc_v4_afgr.sh requires 5 inputs to run correctly, in order these are
  
  1.) Output directory  
  2.) Dicom directory for either magnitude or phase*  
  3.) Dicom directory for either magnitude or phase*  
  4.) The raw T1 image in RPI orientation  
  5.) The extracted T1 image  

  The script will then produce the images seen below in the listed output directory:

Example Output Directory:
    /data/joy/BBL/studies/pnc/processedData/b0map/99991/20111222x6217

Example Output Contents and explanation of what they are:

    99991_20111222x6217_mag1_brain.nii - ??
    99991_20111222x6217_mag1.nii - ??
    99991_20111222x6217_mag2.nii - ??
    99991_20111222x6217_mask.nii - ??
    99991_20111222x6217_rpsmap.nii - distortion map in radians per seconds 
    99991_20111222x6217_shims.txt - ??
    99991_20111222x6217_sortresult.txt - ??

####Example Images
**mag1_brain.nii example images**

![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1Brain/Screen%20Shot%202016-01-29%20at%202.47.04%20PM.png)



**mag1.nii example images**

![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1/Screen%20Shot%202016-01-29%20at%202.36.48%20PM.png)


**mag2.nii example images**

![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag2/Screen%20Shot%202016-01-29%20at%202.50.03%20PM.png)

**mask.nii example images**

![Sagital Phase](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/wikiImages/dicoWikiImages/mask/Screen%20Shot%202016-01-29%20at%202.50.54%20PM.png)

**rpsmap.nii example image**

![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/rpsmap/Screen%20Shot%202016-01-29%20at%202.51.30%20PM.png)


## 2.) Apply B0 Maps to Functional and Perfusion acquisitions ##

To Apply B0 Maps to Images:

    applyDicoCorrectWrapper.sh -r rpsmaps.txt -e /sge/erroroutputpath/ -o /sgeoutputpath/ -l /script/erroroutput/ 

      
Explanation of Execution: _applyDicoCorrectWrapper_ is a script which will take the rps maps, from the output of _

Example Call: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/applyDicoCorrectWrapper.sh -r /home/arosen/dicoFunctionTesting/data/allB0MapList.txt

The output of head /home/arosen/dicoFunctionTesting/data/allB0MapList.txt looks like:
/data/joy/BBL/studies/pnc/processedData/b0map/104078/20110408x4808/104078_20110408x4808_rpsmap.nii
/data/joy/BBL/studies/pnc/processedData/b0map/100031/20100918x3818/100031_20100918x3818_rpsmap.nii
/data/joy/BBL/studies/pnc/processedData/b0map/103572/20101105x4067/103572_20101105x4067_rpsmap.nii
/data/joy/BBL/studies/pnc/processedData/b0map/103572/20120913x7229/103572_20120913x7229_rpsmap.nii
/data/joy/BBL/studies/pnc/processedData/b0map/102886/20110507x4983/102886_20110507x4983_rpsmap.nii


Notes: Each sequence is given a dico directory, within the dico output for the specified subject a *_dico.nii image will be created - this is the corresponding sequences distortion corrected images. This script will only work for the pnc data structure at the moment. 

For sequenceid: idemo 
    bblid: 99991
    scanid: 6217
    dateid: 20111222 

A directory is created in /data/joy/BBL/studies/pnc/processedData/idemo/dico

The created directory is /data/joy/BBL/studies/pnc/processedData/idemo/dico/99991/20111222x6217

The contents of the directory are:
99991_20111222x6217_dico.nii - output distortion corrected image  
 
99991_20111222x6217_shims.txt - ??

99991_20111222x6217_shiftmap.nii - ??


