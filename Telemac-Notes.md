There are currently modules for two Telemac versions, v7 and v8p2r0. You can search for the names of modules with the **module spider** command:

`[blackbear@penobscot ~]$ module spider telemac`

For detailed information about a specific telemac module (including how to load the modules) use the module's full name.

`[blackbear@penobscot ~]$ module spider telemac/v7`  

The version that works best is v7. To get more information about this module you can use the **module show** command like:

`[blackbear@penobscot ~]$ module show telemac/v7`

`-------------------------------------------------------------------------------------------------------------`

   `/opt/ohpc/pub/modulefiles/telemac/v7:`

`-------------------------------------------------------------------------------------------------------------`

`setenv("HOMETEL","/opt/ohpc/pub/telemac/v7")`

`prepend_path("PATH","/opt/ohpc/pub/telemac/v7/scripts/python27")`

`prepend_path("SOURCEFILE","/opt/ohpc/pub/telemac/v7/scripts/python27")`

`prepend_path("SYSTELCFG","/opt/ohpc/pub/telemac/v7/configs/systel.cis-centos.cfg")`

`setenv("USETELCFG","cluster")`

`prepend_path("PYTHONUNBUFFERED","'true'")`

`prepend_path("PYTHONPATH","/opt/ohpc/pub/telemac/v7/scripts/python27")`

`prepend_path("LD_LIBRARY_PATH","/opt/ohpc/pub/telemac/v7/builds/cluster/lib")`

`prepend_path("PYTHONPATH","/opt/ohpc/pub/telemac/v7/builds/cluster/lib")`

`setenv("METISHOME","/opt/ohpc/pub/parmetis/4.0.3")`

`prepend_path("LD_LIBRARY_PATH","/opt/ohpc/pub/parmetis/4.0.3/lib")`

`unload("mvapich2")`

`load("mvapich2-intel/intel-2.2","anaconda2")`

Some useful information: 

* the Telemac software expects the old, obsolete 2.7 version of Python

* the PATH variable gets updated with: /opt/ohpc/pub/telemac/v7/scripts/python27 added to the beginning

* the Telemac configuration file is: /opt/ohpc/pub/telemac/v7/configs/systel.cis-centos.cfg

* specific versions of MVAPICH2 (MPI Distributed Parallel libraries), METIS and Anaconda (Python) are loaded automatically

* The MVAPICH2 and Anaconda modules that are loaded may in turn load other modules.

When you first login, you will have a set of default modules loaded:

`[blackbear@penobscot ~]$ module list`

`Currently Loaded Modules:`

  `1) autotools   2) prun/1.3   3) gnu8/8.3.0   4) mvapich2/2.3.2   5) ohpc`

By loading the Telemac module, it should provide all dependencies to run Telemac. You do not need to worry about setting up Python or MVAPICH2. To load the module run:

`module load telemac/v7`

Then check the module list again. You should see:

`[blackbear@penobscot ~]$ module list`

`Currently Loaded Modules:`

  `1) autotools   3) ohpc         5) intel/2017.1.132           7) gnu8/8.3.0        9) telemac/v7`

  `2) prun/1.3    4) legacy/1.0   6) mvapich2-intel/intel-2.2   8) anaconda2/5.3.1`

The telemac/v7 module is there but also the anaconda2/5.3.1 module has been added. You can also see that the version of the MVAPICH2 module has changed from mvapich2/2.3.2 to mvapich2-intel/intel-2.2. In addition, the intel/2017.1.132 compiler module has been added as well as a module called legacy/1.0. The gnu8/8.3.0 module is still loaded because the Intel compilers require it.

Telemac is different than most programs that are run on the cluster in that in order to submit a job you just run a Telemac command rather than needing to create a job script to submit. The general Telemac commands for running models are:

* telemac1d.py

* telemac2d.py

* telemac3d.py

To find out what options there are for these programs run:

`[blackbear@penobscot ~]$ telemac2d.py --help`

Results will include:

`  --jobname=JOBNAME     specify a jobname for HPC queue tracking`

`  --queue=HPC_QUEUE     specify a queue for HPC queue tracking`

  `--walltime=WALLTIME   specify a walltime for HPC queue tracking`

  `--email=EMAIL         specify an e-mail adress to warn when HPC job is`

                        `finished`

  `--hosts=HOSTS         specify the list of hosts available for parallel mode,`

                        `';' delimited`

  `--ncsize=NCSIZE       the number of processors forced in parallel mode`

  `--nctile=NCTILE       the number of core per node. ncsize/nctile is the`

                        `number of compute nodes`

  `--ncnode=NCNODE       the number of of nodes. ncsize = ncnode*nctile is the`

                        `total number of compute nodes`

In setting up how these parameters are translated to SLURM, some of the descriptions were found to be misleading. Here is an example of what worked for the configuration file:

`mpi_hosts:   penobscot`

`mpi_cmdexec: srun <exename>`

`#`

`par_cmdexec:   <config>/partel  < PARTEL.PAR >> <partel.log>`

`#`

`hpc_stdin: #!/bin/bash -l`

   `#SBATCH --output=<sortiefile>`

   `#SBATCH --error=<exename>.err`

   `#SBATCH --job-name=<jobname>`

   `#SBATCH --partition=<queue>`

   **`#SBATCH --nodes=<nctile>`**

   **`#SBATCH --ntasks-per-node=<ncnode>`**

   **`#SBATCH --mincpus=<ncnode>`**

   `#SBATCH --time=<walltime>`

   `#SBATCH --mem=59gb`

   `module load telemac/v7 anaconda2`

   `<mpi_cmdexec>`

   `exit`

The descriptions in --help for --ncnode and --nctile are backwards. That is, nctile refers to the number of nodes to allocate and --nctile refers to the number of tasks/cores per node to run. Keeping this in mind, a typical command to submit a job would be something like:

`telemac2d.py t2d_gouttedo.cas --nctile=10 --ncnode=6 --walltime="10:00:00" --queue="haswell" --jobname="2d-test"`

The above will allocate 10 nodes and 6 tasks/cores per node for a total of 60 tasks/cores/processes to run the job with. When this command is run a number of things happen:

* a new directory is created based on the name of the input file and the current date/time

* a new program is compiled in that new directory based on the settings of the input file

* a job script is created 

* the job is submitted 
