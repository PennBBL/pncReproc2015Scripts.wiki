There are two major steps for quality checking the cortical surface segmentations outputted 
from FreeSurfer:

1. Outlier Detection: This is a simple R script that will identify subjects with cortical 
thickness and surface area values that deviate from the rest of your subjects.
  * required script: outliers.R (located under the enimga github repository)
  * also found on monstrum: /import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/progs/enigma_outliers/outliers.R

  1. run the script: R --no-save --slave < outliers.R > outliers.log
  2. this will generate a log file that will tell you which subjects are outliers and for which structures they are outliers. 

2. External Surface Method: This is loosely based on the QATools for FreeSurfer. This 
creates a webpage with external views of the segmentations from different angles.
  * required script: fsqc.sh
  (/import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/progs/fsqc.sh)

  1. The script fsqc.sh will create a webpage with lateral and medial snapshots of pial surface 
reconstructions colored with cortical labels.  To run the script, first source FreeSurfer’s environment variable $SUBJECTS_DIR to point to your subjects directory. 
  2. Next create a directory to contain the snapshots (.tif image files). Change to this directory and run the script: source /enigma/Parent_Folder/scripts/fsqc.sh.
  3. Output: series of .tif image files and index.html (firefox index.html to view images)
  4. Compare all images to the desikan killiany atlas
    * If cortical labels are bad: Mark poorly segmented cortical regions with "NA" (without the quotes) in BOTH CSV files
    * If the whole subject is poorly segmented (like in the example) you can delete the subject's row from the data files or mark all of the entries in a subject's row with "NA".
