This script contains the definition for the class MCMC_results and its subclass MCMC_batch. 

**`class MCMC_results(mean_file, lower_file, upper_file)`**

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

Creates a MCMC_results object which contains all of these results. 

Parameters:
* **mean_file:**
* **mean_file:**
* **mean_file:**
* **mean_file:**
* **mean_file:**