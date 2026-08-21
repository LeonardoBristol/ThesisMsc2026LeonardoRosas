The following document describes the contents of the files and how to navigate around

=====Documents=====

This directory contains only the presentation and reports used during evaluation of the thesis


====Analysis=====

This directory contains the in-depth analysis. It includes input files, running scripts, outputs and documents containing a clear list of results. It is divided in 4 sections

1. Alphafold
This folder contains all the Alphafold work. It has the complex structure predictions for 16 peptides, onelineseq_final.txt, run_af.py and submit.sh which are the files necessary to run Alphafold simulations for the 234 GPCRs available in the onelineseq_final.txt file. For every simulation, the only thing that needs change is in run_af.py file where the peptide sequence needs to be changed every run. 

The results are both put in Neuropeptide_receptor_pair_list.xlsx file in the form of pure sequences as per Alphafold scoring, and Supplementary_material_1 which is referenced in the final report and contains peptide, ID from matching GPCRs, homolog blast_GPCRdb predicted function, binding mode (ICD, ECD or TM) and AlphaFold (AF) score parameters (iPTM, pLDDT).

2. Literature
It contains some papers that were used during the design of the experiments, especially when including Alphafold and Molecular dynamics in the workflow. However, all documents necessary during the experiments and analyses were already referenced in the final project report

3. Molecular dynamics
It contains several files inside. B vitrea lipid composition and SupplementaryMaterial_2 are complementary and describe the details of how the lipid membrane composition during MD simulations was approximated using B. vitrea as model organism.

Next, we have run_md_array, which is basically the file that runs Molecular dynamics simulations using NAMD3. Depending on the amount of simultaneous jobs only #SBATCH --array=0-1 line needs to be changed along with the systems file where the location of each simulated complex is defined.

Experiments directory contains the results of Molecular dynamics. It has the inputs for the experiments (where the step7_input.inp file can be modified to adjust the running time from 1 ns by default to 10 or more nanoseconds), and the results for every type of system. Inside each system and inside charmmxxxxx --> namd an additional file is created called analysis.py that creates files needed for plotting. There is a Plots directory with all the plots detailing results of the simulation. A python script is available for the same.

TMR files were generated using DeepTMHMM and contain the transmembrane domain locations for every GPCR tested. Later domains can be calculated for any GPCR using this tool.

4. Raw data
This directory has its own README file with detailed instructions on how to filter GPCRs for later simulations based on pLDDT, length, cluster and GPCR class. The running scripts, inputs, directories and outputs are available. This was the starting point before running AlphaFold simulations. 



