SIGNAL ESTIMATION  

This script creates the complete signal model and creates a workspace per channel containing everything needed for the limit extraction.

use CMSSW_7_1_5

clone the repository with  
`git clone https://github.com/undeo/aTGC2017-Signal.git`  
run the script with  
`python make_PDF_input_oneCat.py -n`  
possible Options:  
* `-n` read the input-trees and create RooDataHists(-> faster access); needed at the first run or when the input-trees are changed  
* `-c {channel}` only run for {channel} (el or mu)  
* `-p` make plots  
* `--savep` save the plots  
* `-b` run in batch mode  
* `--noatgcint` set atgc-interference terms to zero  
* `--printatgc` print the coefficients of the signal model  
* `--atgc` using different parametrization (lagrangian approach instead of EFT)
