# Introduction

Nvidia provides many containers that are optimized for use on their GPUs. These containers are very handy to have, but sometimes they don't include everything. For instance, there is a set of Tensorflow containers but the containers don't include the matplotlib package. This page describes how to build a new container using the original one that Nvidia provides as a starting point. In the example below, we will start with a TensorFlow 2 container that is provided by Nvidia and we will create a new Singularity Container that has everything from the original container but also includes the matplotlib package.

# Nvidia GPU-optimized Container Catalog

To see the list of containers that Nvidia provides, go to [https://catalog.ngc.nvidia.com/](https://catalog.ngc.nvidia.com/). From here, you can search for containers. For instance, searching for Tensorflow shows:

![customizing-nvidia-containers1](https://github.com/user-attachments/assets/1b5a19b5-ea2d-403e-a56c-6f2b62dcfaf7)

Clicking on the TensorFlow container will give a bunch of information on the container, including how to use it:

![customizing-nvidia-containers2](https://github.com/user-attachments/assets/ac548b15-867e-4bd0-8fc9-a8023b6c6087)

The path to the container can be found by clicking on the "Copy Image Path" button and choosing one of the versions of the container. This will be used 
to create a Definition file. As an example, the most recent one for TensorFlow 2 points to: nvcr.io/nvidia/tensorflow:22.07-tf2-py3 and this will be put into the new Definition file on the second line that starts with "From: "

# Creating the Definition File with the Nvidia Container Path

Open a text editor and create a new file called "new_container.def" with the following contents, where the second line includes the path from the NGC site in the previous step:

```
Bootstrap: docker
From: nvcr.io/nvidia/tensorflow:22.07-tf2-py3

%post

    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        coreutils  

    pip install matplotlib
    echo "Done"
```
In the above example, matplotlib what is being added to the container. You can add other things to the container using the **apt** command, other **pip** commands, and other ways too.
