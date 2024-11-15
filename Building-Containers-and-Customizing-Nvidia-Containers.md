# Introduction - Apptainer

Containers offer a way to encapsulate a whole, sometimes complex, environment into a single file. It also allows software that was built in one environment to be able to be run in another environment. Probably the most widely known container system is Docker. Unfortunately, Docker poses security problems in HPC environments and Singularity (now called Apptainer) was created to address those issues. The ARCSIM clusters use Singularity/Apptainer and thankfully, it was designed to be able to run Docker containers. So, there is a large set of pre-existing containers that can be run. However, sometimes a container does not have all of what you need. For instance, a TensorFlow container might not have all of the Python packages installed. This page will show you how to create a container from an existing container and add packages into it.

# The Definition File

A text file, called a Definition file, is used to describe what needs to be done in order to build the Apptainer container. Here is an example:

```
Bootstrap: docker                              # Start from a Docker container
From: rocker/geospatial                        # Specify the starting container from Docker Hub

%files                                         # Copy files from the host system into the container
                                               # In this case,                                                                     

	/opt/ohpc/pub/JAGS/gnu8-4.3.0 /opt/ohpc/pub/JAGS/gnu8-4.3.0

%environment
	export PATH=/opt/ohpc/pub/JAGS/gnu8-4.3.0/bin:$PATH
	export LD_LIBRARY_PATH=/opt/ohpc/pub/JAGS/gnu8-4.3.0/lib
	export INCLUDE=/opt/ohpc/pub/JAGS/gnu8-4.3.0/include
	export MANPATH=/opt/ohpc/pub/JAGS/gnu8-4.3.0/man

%post
	export PATH=/opt/ohpc/pub/JAGS/gnu8-4.3.0/bin:$PATH
	export LD_LIBRARY_PATH=/opt/ohpc/pub/JAGS/gnu8-4.3.0/lib
	export INCLUDE=/opt/ohpc/pub/JAGS/gnu8-4.3.0/include
	export MANPATH=/opt/ohpc/pub/JAGS/gnu8-4.3.0/man

	R --vanilla -e 'install.packages("rjags", repos="http://cran.us.r-project.org")'
	R --vanilla -e 'install.packages("landscapemetrics", repos="http://cran.us.r-project.org")'
	R --vanilla -e 'install.packages("dismo", repos="http://cran.us.r-project.org")'
	R --vanilla -e 'install.packages("randomForest", repos="http://cran.us.r-project.org")'
	R --vanilla -e 'install.packages("kernlab", repos="http://cran.us.r-project.org")'
	R --vanilla -e 'install.packages("tidyverse", repos="http://cran.us.r-project.org")'
	R --vanilla -e 'install.packages("jagsUI", repos="http://cran.us.r-project.org")'

# %runscript
#	R $@

%help

	This container is the R rocker/geospatial container with the addition of the 
	landscapemetrics R package. 
```

Clicking on the TensorFlow container will give a bunch of information on the container, including how to use it:

![container-building1](https://github.com/user-attachments/assets/095d1856-89de-4028-9a86-6af98ce2be46)

The path to the container can be found by clicking on the "Copy Image Path" button and choosing one of the versions of the container. This will be used when we need to create a Definition file. As an example, one for TensorFlow 2 points to: nvcr.io/nvidia/tensorflow:22.07-tf2-py3 and this will be put into the new Definition file on the second line that starts with "From: ". It's usually best to use the newest version unless you know of an incompatibility issue.

# Creating the Definition File with the Nvidia Container Path

On Katahdin, open a text editor and create a new file called "new_container.def with the following contents, where the second line includes the path that you got from the NGC site in the previous step:


