# Introduction

Python is a popular programming tool for use on many types of systems, including HPC systems. Python has many packages that can be added. So many that it doesn't make sense to try to have all of them installed in a centrally managed Python environment. So how can you install the packages that you need? Virtual Environments. When you create a Virtual Environment (VE), you create an environment that inherits the base, system-wide Python environment but in your own user space. Once someone's VE is created and enabled, that person can install packages into that VE. You can create multiple VEs for different tasks. This makes it easier to manage packages that may have conflicting version requirements.

# Creating and using Anaconda3 Virtual Environments

For the most part, we use Anaconda3 as the version of Python for use on the ACG HPC systems. To load Anaconda3 into your shell environment run the following in your a terminal session on Katahdin:

`module load anaconda3`

By default, this does not initialize Virtual Environments in Anaconda. This is important because the VE system and SLURM do not always work well together. In order to initialize your "base" Virtual Environment, run:

`$INIT_CONDA`

Next, create a Conda Virtual Environment (you can name it anything; the last parameter):

`conda create --name cadillac`

Then, to activate that VE to be able to use it and install packages into it:

`conda activate cadillac`

From there, you can install packages into your new VE using the "conda" command or the "pip" command:

`conda install numpy`

`pip install numpy`

