To calculate pressure while performing long range coloumb interaction, please follow the steps mentioned below. To calculate pressure simple make changes mentioned below and recompile the code and directly start running your simulation, caveat - The simulation will run slower than normal, this is obvious due to large amount of data being copied back to CPU.

* change directory to gpupolyfoam code - `cd gpupolyfoam`  
* Ensure that there are no changes to be committed or saved to git  
    * To check run `git status` if you see nothing to be committed move to next step  
* run `git fetch origin`  
* once the above command is finished run `git checkout -b virial origin/virial`  
* By now you should have pressure calculation code on you local machine next you should recompile the code  
* run `wclean && wmake USE_OMM=POLY `
