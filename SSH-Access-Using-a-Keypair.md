# Introduction

Key-based SSH authentication provides a convenient and secure way of starting an SSH session on a login node without using a password. This page takes you through the steps to create a new keypair and use it to connect to login1, the primary login node for the Penobscot Cluster. 

# Step 1: Generate the Keypair

On your own computer, open a Terminal or Command Prompt window and type

`ssh-keygen -t ed25519 -a 100`

(Note: the ssh-keygen command should be present on Linux, Mac and recent Windows systems. If you don't have the command, you can generate a keypair with a different tool. Contact us through the [ARCSIM Services Request Form](https://umaine.edu/arcsim/arcsim-services-request/) for help.)

Press enter to accept the default name/location for the new private key. (If you're warned about overwriting an existing file, don't do it, you might lose access to a different system. You may be able to use your existing keys, contact [ARCSIM Services Request Form](https://umaine.edu/arcsim/arcsim-services-request/) for assistance.)

You'll be prompted for a passphrase, which you'll need to enter twice. The passphrase provides an added layer of security in case your computer is compromised. 

The keypair consists of a private key, which never leaves your computer, and a public key, which other computers can use to encrypt data so that it can only be read with your private key. You'll need to copy your public key to your HPC account. To see your public key, type
```
type .ssh\id_ed25519.pub					(Windows)

cat .ssh/id_ed25519.pub					(Linux or MacOS)
```

