# Introduction

Containers offer a way to encapsulate a whole, sometimes complex, environment into a single file. It also allows software that was built in one environment to be able to be run in another environment. Probably the most widely known container system is Docker. Unfortunately, Docker poses security problems in HPC environments and Singularity (now called Apptainer) was created to address those issues. The ARCSIM clusters use Singularity/Apptainer and thankfully, it was designed to be able to run Docker containers. So, there is a large set of pre-existing containers that can be run. However, sometimes a container does not have all of what you need. For instance, a TensorFlow container might not have all of the Python packages installed. This page will show you how to create a container from an existing container and add packages into it.

# The Definition File

A text file, called a Definition file, is used to describe what needs to be done in order to build the Apptainer container. Here is an example: