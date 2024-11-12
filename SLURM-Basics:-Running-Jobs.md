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

`sbatch script-name`

The email directives are optional. 

**squeue:** Command to Check all jobs in the queue:

`squeue`

or to check all jobs in the queue:

`squeue -u user-name`

Another form of this command is just "sq" which does the same thing except in a little different format. The main additional information that this command gives is the total number of cores for the job in the second to last column.

**sinfo:** Command to get the status of all of the Slurm partitions:

`sinfo`


`PARTITION    AVAIL  TIMELIMIT  NODES  STATE NODELIST`

`debug           up   infinite      1    mix node-153`

`haswell*        up   infinite      4  down* node-[127-129,139]`

`haswell*        up   infinite     15    mix node-[55-58,61,81,90,122-123,125-126,130,140-142]`

`haswell*        up   infinite     67   idle node-[59,63-80,82-89,91-121,124,131-138]`

`haswell-test    up   infinite      1   idle node-62`

`skylake         up   infinite      1 drain* node-148`

`skylake         up   infinite      4    mix node-[143-144,149-150]`

`skylake         up   infinite      3   idle node-[145-147]`

`gpu             up   infinite      1    mix gpu node-[g101,g102,g103,g104,g105]`

`epyc            up   infinite      4    mix node-[151,153,155,158,163]`

`epyc            up   infinite      1  alloc node-152`

`epyc            up   infinite      7   idle node-[154,156-157,159-162,164]`

`epyc-hm         up   infinite      2  alloc node-[167-168]`

`epyc-hm         up   infinite      2   idle node-[169-170]`

