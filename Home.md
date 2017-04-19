SIGNAL ESTIMATION  

This script creates the complete signal model and creates a datacard and a workspace per channel containing everything needed for the limit extraction.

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

the workspaces for the different channels can now be combined with  
`text2workspace.py aC_WWWZ_simfit.txt -o workspace_simfit.root -P CombinedEWKAnalysis.CommonTools.ACModel:par1par2par3_TF3_shape_Model --PO channels=WWWZ_sig_el,WWWZ_sig_mu,WWWZ_sb_lo_el,WWWZ_sb_lo_mu,WWWZ_sb_hi_el,WWWZ_sb_hi_mu --PO poi=cwww,ccw,cb --PO range_cwww=-20,20 --PO range_ccw=-30,30 --PO range_cb=-75,75`
