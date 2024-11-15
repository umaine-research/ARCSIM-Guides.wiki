# Introduction and Prerequisites

Rclone is a program that allows you to manage files on cloud storage, including Google Drive. This page will walk you through the process of setting up your Google Drive "My Drive" folder on the Penobscot cluster so you can copy files between your cloud storage drive and your ARCSIM HPC account. 

Setting up Google Drive with Rclone requires an account with access to ARCSIM's Open OnDemand server, so if you don't already have one, read through the guide on [Connecting to Penobscot](https://github.com/umaine-research/ARCSIM-Guides/wiki/Connecting-to-Penobscot) before continuing.

# Accessing Your My Drive

Connect to [https://login.acg.maine.edu/ ](https://login.acg.maine.edu/ ) and log in with your UMS SSO credentials. From the Open OnDemand dashboard, choose Interactive Apps | Penobscot Cluster Desktop. Press the Launch button to start the job, wait for it to begin running, then press Launch Penobscot Cluster Desktop to connect to it. 

In your graphical desktop, open a terminal window (the button is in the menu bar at the top of the screen) and type the command:

`rclone config create mydrive drive`

Right-click on the link in the terminal window and choose Open Link from the menu. 

![google-drive-on-penobscot1](https://github.com/user-attachments/assets/7376f3fb-35e8-4d41-ae89-bc92f4c5cfcc)

Rclone will open a browser window for you to sign in and provide access to your Google Drive. Sign in with the same credentials you use for your @maine.edu gmail account. When you get to the "Success" page, close the browser window. 

![google-drive-on-penobscot2](https://github.com/user-attachments/assets/570364ae-c410-4fd5-bdfa-a470e6b93889)
![google-drive-on-penobscot3](https://github.com/user-attachments/assets/1284fb01-c497-4303-b5a8-cdbd08d935ce)
![google-drive-on-penobscot4](https://github.com/user-attachments/assets/5674b69c-95ae-4ac5-b429-7ef3e6f95558)

# Rclone Commands

At this point rclone is set up for access to your Google Drive My Drive with the name "mydrive" and you can copy files from the shell using the rclone command line interface (i.e., you don't need a desktop session). Common commands: 
```
#list all files on your My Drive
#(recursively including subfolders).
rclone ls mydrive:

#list files in the project1 folder.
rclone ls mydrive:project1

#list directories in the root folder of your My Drive.
rclone lsd mydrive:

#copy inputs.dat to the current directory. 
rclone copy mydrive:project1/inputs.dat .

#copy outputs.dat from the bigrun directory
#to the project1 folder on My Drive. 
rclone copy bigrun/outputs.dat mydrive:project1
```
You can use data from Google Drive to set up your runs and you can copy run results to Google Drive. Accessing Google Drive from within a compute job is not recommended as the connection between UMS and Google's servers is much slower than the local connection to HPC storage resources. 

# Accessing a Shared Drive

If you want to access a Google Drive shared drive/team drive with rclone, you need the drive root folder ID. The easiest way to get this ID is by navigating to the the shared drive in the Google Drive web interface. The ID will be at the end of the URL in the location bar.

![google-drive-on-penobscot5](https://github.com/user-attachments/assets/e3e7cc2c-e8e3-4854-82ba-feda72a0c43b)

The following command lists the files/folders in the root directory of the drive with ID THiSiSAlOngIDtotyPe.

`rclone lsd mydrive: --drive-root-folder-id THiSiSAlOngIDtotyPe`

If you frequently access that drive you might want to create an environment variable for that ID. 
```
echo "export XYZTeamDrive=THiSiSAlOngIDtotyPe" >> ~/.bashrc
source ~/.bashrc
rclone lsd mydrive: --drive-root-folder-id $XYZTeamDrive
```