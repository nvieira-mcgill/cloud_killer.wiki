`cloud_killer_lib` contains functions divided into the following sections:

**1. EPIC data:** extracting the EPIC data of interest.

**2. Forward model:** the kernel and lightcurve as defined by the forward model.

**3. Statistics:** quantities such as the prior, posterior, etc. needed for MCMC.

**4. Emcee:** the actual MCMC. Initialize walkers, make a Markov chain, plot the walkers for one or more parameters, etc.

**5. MCMC results:** extract the mean parameters, or whatever percentile you wish, from the MCMC results. Write them to files. 

**6. Visualizing results:** feed the inferred albedo map into the forward model or produce an Eckert IV projection to visualize the results. 

**7. Utility:** at present, a single function for computing the calendar date given some integer day. 

These are outlined here. 

## 1. EPIC data
**`EPIC_data(day, plot=True):`**

**Input:** A date (`int`) after 13 June 2015 00:00:00 and a boolean indicating whether or not to plot the raw 
data or just return it. 

**Output:** Time spanned by the day of interest, the longitude (in degrees) spanned by this day, the apparent albedo and error on apparent albedo of this data, and a boolean indicating if the returned dataset contains nans.

## 2. Forward model
**`kernel(longitude, phi_obs):`**

**Input:** An array of longitudes and the initial sub-observer longitude `phi_obs`.

**Output:** The kernel of the forward model. 

Computes the kernel predicted by the forward model.

***

**`lightcurve(albedos, time_days=1.0, long_frac=1.0, n=10000, phi_obs_0=0.0, 
               plot=False, alb=False):`**

**Input:** An array of albedos A(phi), the time in days which the model should span (default: 1.0), the longitude as a fraction of 2π which the model should span (default: 1.0), the no. of points n to generate (default: 10000), the initial sub-observer longitude (default: 0.0), a boolean indicating whether or not to plot the lightcurve (default: False), and a boolean indicating whether to return the reflectance or to apply the multiplicative factor of 3/2 such that the lightcurve's units match those of EPIC data.

**Output:** The lightcurve, in units of reflectance or apparent albedo. 

Computes the lightcurve A*(t) predicted by the forward model.

***
**`fit_EPIC(day, plot_raw=False, verbose=False)`**

**Input:** A day of interest in the EPIC data, a boolean indicating whether to plot the raw data separately, and a boolean indicating whether to print the timespan, phi-span, and initial sub-observer longitude of the fit.

**Output:** None

"Fits" the chosen day of EPIC data with the forward model by just plugging in the EPIC data directly. This amounts to interpreting the lightcurve  A*(t) as an albedo map A(phi).

***
**`fit_EPIC_maxlike(day, ndim, plot_raw=False, verbose=False)`**

**Input:** A day of interest in the EPIC data, the number of slices in the
    albedo map to be produced, a boolean indicating whether to
    plot the raw data separately, and a boolean indicating whether to print 
    the timespan, phi-span, and initial phi of the fit. 

**Output:** None

Fits the chosen day of EPIC data by maximizing the likelihood.

## 3. Statistics
**`chisq_calc(data, data_err, model, reduced=False, verbose=False)`**

**Input:** Data, error on data, a model to data, a boolean speciying which 
    chisq to return (per datum or not) and a boolean indicating whether to print the reduced chisq.

**Output:** chisq OR reduced chisq.

Currently unused. 

***
**`lnlike(alpha, time, ref, ref_err)`**

**Input:** Array of albedos A(phi) to feed into the forward model and the time, 
    lightcurve, and error on the lightcurve of the data being fit.

**Output:** The ln(likelihood) of the model. 

Feeds the albedos into the forward model and produces a model, compares 
    the model to the data, then assesses the likelihood of a set of 
    given observations. Likelihood assessed using chi-squared.

***
**`opt_lnlike(alpha, time, ref, ref_err)`**

**Input:** Guesses for the fit parameters (alpha, an array of albedos, 
    representing A(phi)) and the time, lightcurve, and error on the lightcurve 
    of the data being fit.

**Output:** The values of albedos with maximum likelihood.

Maximizes the ln(likelihood).

***
**`lnprior(alpha)`**

**Input:** Guesses for the fit parameters (alpha, an array of albedos,
    representing A(phi)).

**Output:** The ln(prior) for a given set of albedos. 

***
**`lnpost(alpha, time, ref, ref_err)`**

**Input:** guesses for the fit parameters (alpha, an array of albedos,
    representing A(phi)) and the time, lightcurve, and error on the lightcurve 
    of the data being fit.

**Output:** ln(posterior)

## 4. Emcee
**`init_walkers(alpha, time, ref, ref_err, ndim, nwalkers)`**

**Input:** Guesses for the fit parameters (alpha, an array of albedos,
    representing A(phi)), the time, lightcurve, and error on the lightcurve of 
    the data being fit, the number of dimensions (i.e., albedo  slices to be 
    fit), and the number of walkers to initialize.

**Output:** The initial positions of all walkers in the ndim-dimensional 
    parameter space.

Initializes the walkers in albedo-space in a Gaussian "ball" centered 
on the parameters which maximize the likelihood.

***
**`make_chain(nwalkers, nsteps, ndim, day=None, alpha=None)`**

**Input:** The number of albedo slices (parameters) being fit, the number of 
    walkers, and the number of steps to take in the chain, and either the day
    of interest in the EPIC data or an array of artificial albedos. 

**Output:** An emcee sampler object's chain.

Runs MCMC on either EPIC data for the given day of interest to see if MCMC 
can obtain the map A(phi) which produced the lightcurve, OR, runs MCMC with
some artificial albedo map A(phi) to see if MCMC can recover the input map.

***
**`flatten_chain(chain, burnin)`**

**Input:** An `emcee` sampler chain and the steps taken during the burnin.

**Output:** A flattened chain, ignoring all steps pre-burnin.

***
**`walker_paths_1dim(chain, dimension)`**

**Input:** An `emcee` sampler chain and the dimension (parameter, beginning 
    at 0 and ending at ndim-1) of interest.

**Output:** (nwalker x nsteps) 2D array of paths for each walker.

Builds a 2D array where each entry in the array represents a single walker 
and each subarray contains the path taken by a particular walker in 
parameter space. 

***
**`plot_walkers_1dim(chain, dimension)`**

**Input:** A chain produced by `emcee` and the dimension (parameter, beginning 
    at 0 and ending at ndim-1) we wish to plot.

**Output:** None

Plots the paths of all walkers for a single dimension (parameter) in the 
given chain. 

***
**`plot_walkers_all(chain)`**

**Input:** An `emcee` sampler chain.

**Output:** None

Plots the paths of all walkers for all dimensions (parameters). Each 
parameter is represented in its own subplot.

***
**`cornerplot(chain, burnin)`**

**Input:** An `emcee` sampler chain and the steps taken during the burnin.

**Output:** None

Produces a corner plot for the fit parameters.

## 5. MCMC results
**`mcmc_results(chain, burnin)`**

**Input:** An `emcee` sampler chain and the steps taken during the burnin.

**Output:** An array representing the mean albedo map found via MCMC

Averages the position of all walkers in each dimension of parameter space 
to obtain the mean MCMC results 

***
**`mcmc_percentiles(chain, burnin, pers=[16,84])`**

**Input:** An `emcee` sampler chain, the steps taken during the burnin, and the desired percentile(s). If a single percentile is desired, the value can be given as an `int` or `float`. Otherwise, an array must be used. Defaults to 16th and 84th percentiles.

**Output:** An array of the percentiles desired by the user (default: 16th and 
    84th) found by MCMC.

***
**`mcmc_write(day, chain, burnin, output_file=None)`**

**Input:** The day being fit, an `emcee` sampler chain, the steps taken during 
    the burnin, and the name of an output file (optional; set automatically
    if none is given).

**Output:** None

Writes the parameters returned by MCMC to a tab-delimited file for 
later loading in. Each column represents an albedo slice. This function is 
designed to be run many times, appending always to the same file, to then 
compare several days of data.

***
**`mcmc_write_percentile(day, chain, burnin, pers=50, output_file=None)`**

**Input:** The day being fit, an `emcee` sampler chain, the steps taken during 
    the burnin, the percentile we wish to write to a file, and the name of an 
    output file (optional; set automatically if none is given) .

**Output:** None

Writes the given percentile (default 50th, i.e., the median) returned by 
MCMC to a tab-delimited file for later loading in. Each column represents
an albedo slice. This function is designed to be run many times, 
appending always to the same file, to then compare several days of data.

Currently only writes one percentile at a time. 


## 6. Visualizing results
**`map_into_fwdmod(chain, burnin, nsamples=None, day=None)`**

**Input:** An `emcee` sampler chain, the steps taken during the burnin, the 
    number of random samples to take (default None), and the day of EPIC data 
    which we are fitting (default is None, in which case, we are plotting 
    the MCMC results for artificial data).

**Output:** None

If `nsamples` is None (default), plots only the result of plugging in the 
mean MCMC results (i.e., A(phi)) into the forward model. If an integer is 
given, takes `nsamples` random samples and plots them as semi-transparent 
black lines.

***
**`map_into_eckert(params, nlats=200, nlons=200, day=None)`**

**Input:** The parameters from MCMC, the no. of latitude points to use (200 by 
    default for resolution purposes), the no. of longitude points to use (200 
    by default so that the gradient between different filled  contours is 
    sharp), and the date of interest for the EPIC data, if desired.

**Output:** None

Produces a map of the Earth with filled countours corresponding to the 
albedo of a given slice. 

** CURRENTLY ONLY WORKS FOR 6 OR 8 SLICES. Should be generalized.

## 7. Utility
**`date_after(d)`**

**Input:** An integer d. 

**Output:** The date, d days after 2015-06-13 00:00:00.000 UTC.

Quickly find out the actual calendar date of some day in the EPIC dataset.



