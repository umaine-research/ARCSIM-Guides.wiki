# Introduction
The HPC clusters use the SLURM Resource Manager and Scheduler. Below is some basic information.

# Slurm Basics
One way to submit jobs is to create a SLURM script that you submit to SLURM with the "sbatch" command. Here is a sample Job script:

`#!/bin/bash`

`#SBATCH --job-name=my_job_name         # Job name`

`#SBATCH --partition=haswell            # Partition/Queue name`

`#SBATCH --mail-type=END,FAIL           # Mail events`

`#SBATCH --mail-user=email@maine.edu    # Where to send mail`

`#SBATCH --ntasks=1                     # Run a single task`

`#SBATCH --cpus-per-task=4              # Run with 4 threads`

`#SBATCH --mem=60gb                     # Job memory request`

`#SBATCH --time=24:00:00                # Time limit hrs:min:sec`

`#SBATCH --output=test_%j.log           # Standard output and error log`

`module load module_name ...`

`srun program param1 ... `