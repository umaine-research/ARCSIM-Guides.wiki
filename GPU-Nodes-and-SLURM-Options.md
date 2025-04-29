# GPU Nodes

ARCSIM's on-prem compute cluster currently has 29 GPU units in 6 nodes, all of them in the Penobscot cluster. 

* node-g101: 2 A100's, each with 80G VRAM
* node-g102: 3 L40's, each with 48G VRAM
* node-g103: 4 A30's, each with 24G VRAM
* node-g104: 8 RTX2080's, each with 11G VRAM (this node was formerly called grtx-1)
* node-g105: 8 A100's, each with 40G VRAM (the DGX system)
* node-g106: 4 A100's, each with 80G VRAM

# SLURM Options

In most cases you'll want your slurm script to ask for a GPU by type with an option like --gres=gpu:a100:1. If you know you'll need one of the higher VRAM GPUs you can add a gpumem request, for example --gres=gpu:a100:1,gpumem:80G. If your job can run on any GPU except the (older, smaller) RTX2080's, you can add --gres=gpu:1,gpumem:12G. 

For AI/ML GPU jobs that use PyTorch or TensorFlow the recommended approach is to use a container based on one of the ones provided by Nvidia in their [NGC Catalog](https://catalog.ngc.nvidia.com/). See [Container Builds and Nvidia Customization](https://github.com/umaine-research/ARCSIM-Guides/wiki/Container-Builds-and-Nvidia-Customization) for step-by-step instructions. 

This is a typical SLURM job script for a job needing one A100 GPU and using a container: 

`#!/bin/bash`  
`#SBATCH --job-name=testnicetfcontainer`  
`#SBATCH --nodes=1`  
`#SBATCH --ntasks-per-node=8`  
`#SBATCH --mem=100G`  
`#SBATCH --time=12:00:00`  
`#SBATCH --output=test_%j_%N.log`  
`#SBATCH --partition=gpu`  
`#SBATCH --gres=gpu:a100:1`  
  
`module load apptainer`  
`cd $HOME/niceproject`  
`apptainer run --nv nice_container.sif python nice_ML_code.py`  

# Monitoring GPU Jobs

Once a job is running, you can check on its GPU utilization by connecting to the GPU node via ssh (from a desktop session or a login node) and typing the nvidia-smi command. Pay particular attention to the power usage (a number close to the capacity is good) and memory usage. 
