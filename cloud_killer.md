This script contains the definition for the class MCMC_results and its subclass MCMC_batch. 

`class` **`MCMC_results(mean_file, lower_file, upper_file)`**

**Input:** 3 files containing the MCMC results spanning several days. The
first file should contain the mean MCMC results, the second should contain
the lower percentile which defines the lower bound on the results, and the 
third should contain the upper percentile. 

Files should be of the format:

    [day] [param] [param] ... [param]
    [day] [param] [param] ... [param]
    ...


For example: 

    123   0.20156770   0.27899910   ...   0.1980002
    125   0.20190029   0.24311212   ...   0.3032190
    ...

Creates a `MCMC_results` object which contains all of these results. 

Parameters:
* **mean_file:** the filename of the mean results file
* **lower_file:** filename of the lower percentile file
* **upper_file:** filename of the upper percentile file
* **means:** 2D array of the albedo of every slice for every day
* **lower_pers:** 2D array of the lower percentile of every slice for every day
* **upper_pers:** 2D array of the upper percentile of every slice for every day
* **days:** array of the days contained in the results
* **ndim:** dimension of the albedo maps contained in the results 


***

`class MCMC_results.`**`MCMC_batch(mean_file, lower_file, upper_file, days) `**

**Input:** the same 3 files as needed by `MCMC_results`, as well as the 
days (as integers, e.g. `[331,332,334,337]`) to create a batch for. 

A sub-class of the `MCMC_results` class, which spans only a few days. Used
to obtain minimum-albedo maps over the days provided when instantiating 
the object.

Parameters: 
* All of the parameters contained by `MCMC_results`, with corresponding updates to `means`, `lower_pers`, `upper_pers` and `days` such that the object only spans the days given when instantiating the object 
* **minima:** array of the minimum mean albedos across the given days for each slice 
* **lower_errs:** array of lower errors on each albedo minimum
* **upper_errs:** array of upper errors on each albedo minimum

***

`MCMC_batch.`**`obtain_minima(days)`**

**Input:** an array of days for which we want to get the minimum albedo 
map. **Run automatically upon creating an MCMC_batch.** 

**Output:** None

***

`MCMC_batch.`**`plot_minima(eckert=False)`**

**Input:** a boolean (default: False) indicating whether to just plot the minimum albedo 
map or to represent it via an Eckert projection. 

**Output:** None

