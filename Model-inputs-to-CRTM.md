Below, we map the variables needed by the CRTM by tracing through their ingest in fv3-jedi and processing in UFO. As an example, we trace the soil moisture variable.

** In UFO ** 

1. The needed variables for CRTM are extracted from the geovals here:

   `src/ufo/operators/crtm/ufo_crtm_utils_mod.F90`

   > *Using the example of soil moisture, it is var_sfc_soilm*

2. The name mapping between these two steps is here:

   `src/ufo/ufo_variables_mod.F90`

    > *for soil moisture,  var_sfc_soilm   = "volume_fraction_of_condensed_water_in_soil"* 

** In fv3-jedi ** 

1.  The CRTM inputs are prepared here:

    `src/fv3jedi/VariableChange/Model2GeoVaLs/fv3jedi_vc_model2geovals_mod.f90`

by passing the variables through the crtm_surface routine in 

    `src/fv3jedi/VariableChange/Utils/surface_variables_mod.f90` 

     > *For soil moisture, volume_fraction_of_condensed_water_in_soil (passed to UFO)  is set to soilm (or, if you don't have that, it will take volumetricSoilMoisture in layer 1) over land, and 1.0 elsewhere. * 

2. If the above variable name are not in your input file, the input name is set in your yaml. 

      > * For soil moisture from GFS history files this will be:
       soilm: soilw1 
       So, in the input file it will be reading in a variable called soilw1. * 

3. Most of the variables are in the sfc file, but are few are in the atm file. This is controlled in this file: 

       `src/fv3jedi/IO/FV3Restart/fv3jedi_io_fms2_mod.f90`
