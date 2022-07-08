The GDASApp is designed for two use cases:
* Within [NOAA-EMC/global-workflow](https://github.com/NOAA-EMC/global-workflow) to support GFS/GDAS cycled forecasts
* As a standalone app to run forward operators or variational DA for evaluation/development purposes

This page will describe how to build and run the GDASApp on supported platforms and will work out of the box for certain time periods for which input datasets are staged.

# Building GDASApp on Supported Platforms
### Currently supported platforms
* NOAA RDHPCS Orion
* NOAA RDHPCS Hera

### Clone GDASApp
```
git clone https://github.com/NOAA-EMC/GDASApp.git
```

### Build GDASApp
There are two methods to build GDASApp, first the preferred way.
With no modules loaded (besides `git/2.28.0` on orion):
```
cd GDASApp
./build.sh -t $platform
```
where `$platform` is one of the supported options: `orion` or `hera`.

This will load all necessary modules, create a build directory, run `ecbuild` to grab JEDI repositories, and build all libraries and executables needed for the GDASApp.

If you get a message like `$PS1 unbound variable` when running the build script, try this alternative approach:
```
module use modulefiles
module load GDAS/$platform
./build.sh
```
This will run the build script in the generic mode assuming that all necessary libraries are already available through the loading of the platform specific lua modules.

The build process will take some time, so grab a coffee and check your email, and come back in ~30-60 mins to ensure everything has been built properly.

# Running GDASApp in Standalone Mode
## Standalone Run Driver Script
In standalone mode, there is one script to be executed by the user that will create a working directory, generate YAML from templates, stage necessary files, and create and submit a batch job to run the specified JEDI executable needed for the GDASApp.

[ush/run_jedi_exe.py](https://github.com/NOAA-EMC/GDASApp/blob/develop/ush/run_jedi_exe.py)

To run this script, first ensure that you have the proper python virtual environment loaded. The easiest way to do this is just to load all of the necessary modules for your supported platform:
```
module use /path/to/clone/of/GDASApp/modulefiles
module load GDAS/$platform
```

Once your environment is setup, just run the script with an argument pointing towards the input YAML file for your case (more information on that YAML file below)
`./run_jedi_exe.py --config /path/to/my/gdasapp_yamlfile.yaml`

This should produce lots of output to the screen, and if all goes well, it should submit a job to the batch scheduler.
## YAML File Examples

## Runtime Directory Details

## Staged Input Datasets