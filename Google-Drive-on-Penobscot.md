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
