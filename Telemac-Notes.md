There are currently modules for two Telemac versions. You can search for the names of modules with the **module spider** command:

`[blackbear@penobscot ~]$ module spider telemac`

For detailed information about a specific "telemac" module (including how to load the modules) use the module's full name.

`[blackbear@penobscot ~]$ module spider telemac/v7`  

The version that seems to work the best is v7. To get more information about this module you can use the **module show** command like:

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

`load("mvapich2-intel/intel-2.2","anaconda2")`hdin ~]$ module show telemac/v7`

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

