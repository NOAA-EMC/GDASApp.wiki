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
There are several example YAML files in the GDASApp repository: [ush/examples/run_jedi_exe](https://github.com/NOAA-EMC/GDASApp/tree/develop/ush/examples/run_jedi_exe)

Let us take a look at one with details on each entry below:
```
working directory: /work2/noaa/stmp/cmartin/gdas_single_test_hofx3d
GDASApp home: /work2/noaa/da/cmartin/GDASApp/work/GDASApp
GDASApp mode: hofx
executable options:
  obs_yaml_dir: /work2/noaa/da/cmartin/GDASApp/work/GDASApp/parm/atm/obs/config
  yaml_template: /work2/noaa/da/cmartin/GDASApp/work/GDASApp/parm/atm/hofx/hofx_nomodel.yaml
  executable: /work2/noaa/da/cmartin/GDASApp/work/GDASApp/build/bin/fv3jedi_hofx_nomodel.x
  obs_list: /work2/noaa/da/cmartin/GDASApp/work/GDASApp/parm/atm/obs/lists/gdas_prototype.yaml
  gdas_fix_root: /work2/noaa/da/cmartin/GDASApp/fix
  atm: true
  layout_x: 4
  layout_y: 4
  atm_window_length: PT6H
  valid_time: 2021-08-01T00:00:00Z
  dump: gdas
  case: C768
  levs: 128
  interp_method: barycentric
job options:
  machine: orion
  account: da-cpu
  queue: debug
  partition: debug
  walltime: '30:00'
  ntasks: 96
  cpus-per-task: 1
  modulepath: /work2/noaa/da/cmartin/GDASApp/work/GDASApp/modulefiles
```
Now let's break down each of these lines individually:

* `working directory:` - this is the path to where all files will be staged, and output will reside, this *must* be writable to you, the user
* `GDASApp home:` - the path to where you cloned the GDASApp repository
* `GDASApp mode:` - this tells the driver script which model (`hofx` or `variational`) you wish to run in
* `executable options:` - this section contains all of the options for running GDASApp in standalone mode
  * `obs_yaml_dir:` - this is the path to where all of the YAML templates for each observation type that contain forward operator, QC, etc. information reside (the default should be `/path/to/GDASApp/parm/atm/obs/config`)
  * `yaml_template:` - this is the path to the high level YAML template to use for your standalone run (it should be consistent with `GDASApp mode` and `executable` options)
  * `executable:` - this is the path to which JEDI executable you wish to run (currently supported are `fv3jedi_hofx_nomodel.x`, `fv3jedi_hofx.x` and `fv3jedi_var.x`)
  * `obs_list:` - the path to a YAML file containing a list of templated paths to the observation YAML templates (that contain forward operator, QC, etc. information)

## Runtime Directory Details

## Staged Input Datasets