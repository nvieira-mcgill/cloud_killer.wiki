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
**`lnlike(alpha, time, ref, ref_err)`**

**Input:** array of albedos A(phi) to feed into the forward model and the time, 
    lightcurve, and error on the lightcurve of the data being fit

**Output:** ln(likelihood)

Feeds the albedos into the forward model and produces a model, compares 
    the model to the data, then assesses the likelihood of a set of 
    given observations. Likelihood assessed using chisq.

***
**`opt_lnlike(alpha, time, ref, ref_err)`**

**Input:** guesses for the fit parameters (alpha, an array of albedos, 
    representing A(phi)) and the time, lightcurve, and error on the lightcurve 
    of the data being fit 

**Output:** The values of albedos with maximum likelihood

Maximizes the ln(likelihood).

***
**`lnprior(alpha)`**

**Input:** guesses for the fit parameters (alpha, an array of albedos,
    representing A(phi))

**Output:** The ln(prior) for a given set of albedos 

***
**`lnpost(alpha, time, ref, ref_err)`**

**Input:** guesses for the fit parameters (alpha, an array of albedos,
    representing A(phi)) and the time, lightcurve, and error on the lightcurve 
    of the data being fit 

**Output:** ln(posterior)

## 4. Emcee
**`init_walkers(alpha, time, ref, ref_err, ndim, nwalkers)`**

**Input:** guesses for the fit parameters (alpha, an array of albedos,
    representing A(phi)), the time, lightcurve, and error on the lightcurve of 
    the data being fit, the number of dimensions (i.e., albedo  slices to be 
    fit), and the number of walkers to initialize

**Output:** the initial positions of all walkers in the ndim-dimensional 
    parameter space

Initializes the walkers in albedo-space in a Gaussian "ball" centered 
on the parameters which maximize the likelihood.

***
**`make_chain(nwalkers, nsteps, ndim, day=None, alpha=None)`**

**Input:** the number of albedo slices (parameters) being fit, the number of 
    walkers, and the number of steps to take in the chain, and either the day
    of interest in the EPIC data or an array of artificial albedos 

**Output:** an emcee sampler object's chain

Runs MCMC on either EPIC data for the given day of interest to see if MCMC 
can obtain the map A(phi) which produced the lightcurve, OR, runs MCMC with
some artificial albedo map A(phi) to see if MCMC can recover the input map.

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



