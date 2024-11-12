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

﻿The ntasks and cpus-per-task change depending on if you have a multi-threaded program (one program that uses multiple threads) vs. a multi-process program (multiple processes like with MPI). In the MPI case, you'd set --ntasks=50 to run with 50 processes. Other directives to control how the job is configured:

`#SBATCH --ntasks-per-node=4           # Run on a 4 cores per node`

`#SBATCH --nodes=2                     # Run on a 2 nodes`

This would be for (for example) an MPI job running with 8 processes.

# Useful SLURM Commands

**sbatch:** Command to submit a job:

