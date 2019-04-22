Before attempting to use the software, read [Cowan et. al.](http://www.physics.mcgill.ca/~cowan/Mapping_Exoplanets.pdf) to understand the physics and principles behind this software. 

# How to use this software:

Two scripts here make up the actual software and two others, `lib_test.py` and `minima_test.py`, are used 
to debug and test the software. Running through the function `run_all()` in `lib_test` will give you a good
idea what functions are at your disposal to solve the inverse problem. 

`cloud_killer_lib` contains functions divided into the following sections:
1. EPIC data
2. Forward model
3. Statistics
4. Emcee
5. Visualizing results
6. Utility 

These are outlined here. 

## 1. EPIC data
**`cloud_killer_lib.EPIC_data(day, plot=True):`**

**Input:** a date (int) after 13 June 2015 00:00:00 and a boolean indicating whether or not to plot the raw 
data or just return it. 

**Output:** time spanned by the day of interest, the longitude (in degrees) spanned by this day, the apparent albedo and error on apparent albedo of this data, and a boolean indicating if the returned dataset contains NaNs.

## 2. Forward model
**`cloud_killer_lib.kernel(longitude, phi_obs):`**

**Input:** an array of longitudes and the initial sub-observer longitude `phi_obs`.

**Output:** the kernel of the forward model. 

Computes the kernel  predicted by the forward model.

**`cloud_killer_lib.lightcurve(albedos, time_days=1.0, long_frac=1.0, n=10000, phi_obs_0=0.0, 
               plot=False, alb=False):`**

