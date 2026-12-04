# Introduction
ARCSIM's Open OnDemand (OOD) server is a web portal which provides convenient access to UMS HPC resources via a web browser. Most users find getting started with HPC using Open OnDemand is easier than using SSH and VNC sessions. Tasks such as managing files, submitting compute jobs and running interactive apps (MATLAB, RStudio, etc) can all be accomplished in a point-and-click interface within one or more browser tabs. The OOD portal provides access to compute resources in the Penobscot cluster. 

# Off-Campus Access
HPC systems are visible from within the UMS networking system, but they are firewalled from outside traffic. The University of Maine System has a VPN service that is available to anyone with a maine.edu email account. Once connected to this VPN, you can connect to the login nodes. The URL for the VPN is:

```https://vpn.maine.edu/```

and you can login to it with your maine.edu credentials (what you use for your email and other services).

## External Collaborators

External collaborators require a sponsored Person of Interest (POI) account to access Penobscot. The sponsoring UMS researcher must initiate the request and explain why access is needed.

The sponsor should complete the [Person of Interest form](https://umaine.edu/research/resource/person-of-interest/) and submit it to HR/Payroll following the instructions on page 2 of the form.

Once the UMS account is active, contact ARCSIM through the [ARCSIM Services Request Form](https://umaine.edu/arcsim/arcsim-services-request/) to arrange individual HPC access and the appropriate project billing. Off-campus access through either Open OnDemand or SSH also requires access to the UMS VPN.

# Connecting and Logging In
To access the OnDemand portal, open your web browser and point it to the address below.
Your Home Directory for the Files app is the root directory of your HPC account storage, i.e., where you are when you first log in to Katahdin or Penobscot/Login1 via SSH. 

```https://login1.acg.maine.edu```

Log in with your UMS IT username and password, the same credentials you use to log in to your @maine.edu email account. If you need help with access, or need to create an account, go to the [ARCSIM Services Request Form](https://umaine.edu/arcsim/arcsim-services-request/). Once logged in, your HPC account username will be shown in the top right of the navigation bar.

![connect_penobscot1](https://github.com/user-attachments/assets/27948998-423f-41d4-8358-f7a0aa5355a9)

# Uploading and Downloading Files
Open OnDemand includes a file manager app with an easy, point-and-click user interface for common actions like moving, copying, renaming, uploading, downloading and deleting files. It also includes a simple text editor. Select Files | Home Directory from the top navigation menu to launch the Files app.

![connect_penobscot2](https://github.com/user-attachments/assets/f7c0cb97-b1ba-4994-bb99-cd458b5734db)
![connect_penobscot3](https://github.com/user-attachments/assets/1be0578e-41f5-4cbd-957f-4ab2afaf759a)

Your Home Directory for the Files app is the root directory of your ARCSIM HPC account storage, i.e., where you are when you first log in to  Penobscot/Login1 via SSH. 

# Viewing Active Jobs

To view the active jobs on the Penobscot cluster, select Jobs | Active Jobs from the top navigation menu. Active jobs are those that are queued, running or recently completed. Initially the app will only display your jobs, but you can change that to all jobs using the button at the top right.

![connect_penobscot4](https://github.com/user-attachments/assets/649d539f-25e9-46a4-88f3-f31deb0bdf8a)

# Starting a Desktop Session

It's easy to start a graphical desktop session on a compute node. Select Interactive Apps | Penobscot Cluster Desktop from the top navigation menu. Desktop sessions run inside slurm jobs, and jobs on the Penobscot cluster are currently limited to two weeks / 336 hours (this will be increased in the future). If you will be performing light work like editing text files and submitting slurm jobs, select 1-4 cores on a node in the Haswell partition. If you will be doing compute-intensive work within the desktop session, you can ask for more resources, up to 96 cores on an EPYC node.

![connect_penobscot5](https://github.com/user-attachments/assets/479e7521-e5d9-4432-9a20-d06558946c02)

Once you press the Launch button to request a desktop session, the system will start a job on a compute node, which typically takes about 30 seconds. When the job is ready the card for the session will turn green and you can then connect to it with the Launch Penobscot Cluster Desktop button. Note that if you lose your connection to a desktop session, such as if you take your computer out of wifi range, your desktop job will continue to run for the allotted time and you can reconnect to it in the same way. 

![connect_penobscot6](https://github.com/user-attachments/assets/a1eaf3e9-11f2-42eb-9e6b-b7b6b7212522)
![connect_penobscot7](https://github.com/user-attachments/assets/23761ec9-9680-4f20-a596-4e082cdc14a2)

The session will appear as a regular Linux MATE desktop within a browser tab, and will persist until you shut it down (System | Shut Down from within the desktop), cancel it (the Cancel button in My Interactive Sessions) or it reaches the job time limit.

Programs you run from the desktop are on a compute node and use the resources requested when you started the desktop session job. When you open a Terminal, it will be running on the compute node. If you're using the desktop session to submit jobs, in most cases you will want to ssh to the login node (login1) and call sbatch from there, to avoid confusing slurm by submitting jobs from within a job. 

# Ending a Desktop Session

NOTE: You must cancel the job from within the browser interface. If you close the browser window without cancelling the job it will continue to run until it times out.

# Using Interactive Apps: RStudio, MATLAB, Jupyter Notebook

Open OnDemand provides specific interactive apps for working with RStudio, MATLAB and Jupyter. Launching one of these apps is similar to starting a desktop session, select Interactive Apps | RStudio or MATLAB/Jupyter and start a job with appropriate resources (time, cores, memory). The session will persist until you cancel it from Open OnDemand or quit the app (e.g., File | Quit Session in RStudio). 






