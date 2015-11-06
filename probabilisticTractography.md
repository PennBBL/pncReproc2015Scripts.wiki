**1.) Select sample to run bedpostx on chead**  

Info: _BedpostX runs Markov Chain Monte Carlo sampling to build up distributions on diffusion parameters at each voxel. It creates all the files necessary for running probabilistic tractography_

- Subject sample based on QA_Include=1 from /data/jag/BBL/studies/pnc/subjectData/go1_dti_qa_1601_FINAL_QA_slack.csv  

- Sample used for go1 bedpostx: /data/jag/BBL/studies/pnc/subjectData/go1_bedpostX/full_go1_dti_qaInclude_n1210.csv

**2.) Submit bedpostx.sh**

Info: _This script creates bedpostx_input directory for each subject, establishes symlinks to roalfDti data (dico_dico.nii, subject-specific bvecs, bvals, no_diff_brain_mask.nii), and calls /share/apps/fsl/5.0.5/bin/bedpostx. On chead, it is essential to disable bedpostx GPU-dependencies by undefining the environmental variable FSLGECUDAQ -- this variable is automatically defined upon login to chead when fsl.sh is sourced. We do this by exporting a null variable for FSLGECUDAQ, and adding the '-c' flag to bedpostx call, which prevents the use of CUDA hardware (which chead does not have)._

- Script path: /data/jag/BBL/projects/pncReproc2015/pncReproc2015Scripts/diffusion/probabilistic/bedpostx.sh

- Note that you do NOT call qsub in this script. Bedpostx automatically parallelizes tasks and submits jobs to all.q on its own