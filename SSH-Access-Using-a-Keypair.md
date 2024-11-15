# Introduction

Key-based SSH authentication provides a convenient and secure way of starting an SSH session on a login node without using a password. This page takes you through the steps to create a new keypair and use it to connect to login1, the primary login node for the Penobscot Cluster. 

# Step 1: Generate the Keypair

On your own computer, open a Terminal or Command Prompt window and type

`ssh-keygen -t ed25519 -a 100`

(Note: the ssh-keygen command should be present on Linux, Mac and recent Windows systems. If you don't have the command, you can generate a keypair with a different tool. Contact us through the [ARCSIM Services Request Form](https://umaine.edu/arcsim/arcsim-services-request/) for help.)