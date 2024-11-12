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



