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
5. MCMC results
6. Visualizing results
7. Utility 

These are outlined here. 

## 1. EPIC data
**`EPIC_data(day, plot=True):`**

**Input:** a date (int) after 13 June 2015 00:00:00 and a boolean indicating whether or not to plot the raw 
data or just return it. 

**Output:** time spanned by the day of interest, the longitude (in degrees) spanned by this day, the apparent albedo and error on apparent albedo of this data, and a boolean indicating if the returned dataset contains NaNs.

## 2. Forward model
**`kernel(longitude, phi_obs):`**

**Input:** an array of longitudes and the initial sub-observer longitude `phi_obs`.

**Output:** the kernel of the forward model. 

Computes the kernel predicted by the forward model.

***

**`lightcurve(albedos, time_days=1.0, long_frac=1.0, n=10000, phi_obs_0=0.0, 
               plot=False, alb=False):`**

**Input:** an array of albedos, the time in days which the model should span (default: 1.0), the longitude as a fraction of 2pi which the model should span (default: 1.0), the no. of points n to generate (default: 10000), the initial sub-observer longitude (default: 0.0), a boolean indicating whether or not to plot the lightcurve (default: False), and a boolean indicating whether to return the reflectance or to apply the multiplicative factor of 3/2 such that the lightcurve's units match those of EPIC data.

**Output:** the lightcurve, in units of reflectance or apparent albedo 

Computes the lightcurve A*(t) predicted by the forward model.

***
**`fit_EPIC(day, plot_raw=False, verbose=False)`**

**Input:** a day of interest in the EPIC data, a boolean indicating whether to plot the raw data separately, and a boolean indicating whether to print the timespan, phi-span, and initial sub-observer longitude of the fit.

**Output:** None

"Fits" the chosen day of EPIC data with the forward model by just plugging in the EPIC data directly. This amounts to interpreting the lightcurve  A*(t) as an albedo map A(phi).

***
**`fit_EPIC_maxlike(day, ndim, plot_raw=False, verbose=False)`**

**Input:** a day of interest in the EPIC data, the number of slices in the
    albedo map to be produced, a boolean indicating whether to
    plot the raw data separately, and a boolean indicating whether to print 
    the timespan, phi-span, and initial phi of the fit. 

**Output:** None

Fits the chosen day of EPIC data by maximizing the likelihood.

## 3. Statistics
**`chisq_calc(data, data_err, model, reduced=False, verbose=False)`**

**Input:** data, error on data, a model to data, a boolean speciying which 
    chisq to return and a boolean indicating whether to print the reduced chisq

**Output:** chisq OR reduced chisq

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

## 4. Emcee
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

## 5. MCMC results
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 


## 6. Visualizing results
**`function`**

**Input:** 

**Output:** 

***
**`function`**

**Input:** 

**Output:** 

## 7. Utility
**`function`**

**Input:** 

**Output:** 



