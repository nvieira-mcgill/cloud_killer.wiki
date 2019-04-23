Before attempting to use the software, read [Cowan et. al.](http://www.physics.mcgill.ca/~cowan/Mapping_Exoplanets.pdf) to understand the physics and principles behind this software. 

# How to use this software:

Two scripts here make up the actual software: `cloud_killer_lib.py` and `cloud_killer.py`. Two others, `lib_test.py` and `minima_test.py`, are used to debug and test the software. Running through the function `run_all()` in `lib_test` will give you a good idea what functions are at your disposal to solve the inverse problem. Running through `cloud_killer` will tell you how we then take the albedo maps inferred from multiple 24h periods and combine them to try and make cloudless albedo maps. 

## cloud_killer_lib

A series of helper functions have been written to import EPIC data, compute the forward model as defined in Cowan et al., and compute the Bayesian probabilities required by the `emcee` module which handles all of the MCMC. These are documented here. 

In this section, we instead show everything which can actually be done with `cloud_killer_lib`. We look at the light curve from day 400 of the EPIC data (where day 1 was 13 June 2015) for example. We prepare an 8-slice albedo map. Note that, at present, certain functions can only be used with 6 OR 8-slice albedo maps. 


First, to see the raw EPIC data:
 
    import cloud_killer_lib as ck_lib
    test_date = 400
    ck_lib.EPIC_data(test_date)


This produces a plot of the raw EPIC lightcurve for this date. To perform the actual MCMC and obtain a Markov chain for this day of EPIC data, we set a number of walkers, a number of steps to take, and the number of longitudinal slices in our albedo map:

    nwalkers = 100
    nsteps = 500
    ndim = 8
    chain = ck_lib.make_chain(nwalkers, nsteps, ndim, day=test_date)


Which returns a Markov chain composed of `nwalkers` walkers which take `nsteps` steps in an `ndim`-dimensional albedo-space. We can then plot all of the walkers' paths, to see if the walkers have successfully burnt in.
    
    ck_lib.plot_walkers_all(chain) 


We can see from this plot that the walkers have burnt in around 150 steps in. We can then produce a corner plot of the albedo parameters which omits the burnin:

    burnin = 150
    ck_lib.cornerplot(chain, burnin) 


Which allows us to look at the relationship between different parameters. Currently, these plots show an unphysical correlation between parameters. However, we'll pretend that we're happy with this corner plot and extract the MCMC results. We'll also write them to a file. 
    
    datafile = "MCMC_results.dat"
    ck_lib.mcmc_write(test_date, chain, burnin, datafile)


The file MCMC_results.dat will then contain something like:

    400	0.2191255021182123	0.21111438136429184	0.22478188136362415	0.17959244555266032	0.18413146983490422	0.26908315055252463	0.24117259370309557	0.2657541228816286


Where the first entry is the day of interest and the following entries are the albedo values contained in the array `albmap`. If this datafile does not already exist, it will be created. However, if it already exists, it will instead append this line to the existing file. This can be used to create a file containing multiple days' results. For example:

    ...
    396	0.18766748739356387	0.2377121391548301	0.18763556152286184	0.18809199803058355	0.20439031382236414	0.2702483654126977	0.24158976808976784	0.26487759653774845	
	397	0.17669461061655573	0.23106218034928586	0.21323631352478944	0.17560229032900787	0.18589862877735738	0.27611267764181363	0.2323038712490955	0.28241874173761256	
	398	0.19056482928130553	0.24241870045293595	0.19166456428434203	0.1708050016245595	0.21350357124628383	0.2587568640894455	0.2598935959385896	0.25450098057822956	
	399	0.21346972574966908	0.2300666548575614	0.2028728086521232	0.18110962430726693	0.19143176532053782	0.2611331162361879	0.23018309039455992	0.27532826277000794	
	400	0.2191255021182123	0.21111438136429184	0.22478188136362415	0.17959244555266032	0.18413146983490422	0.26908315055252463	0.24117259370309557	0.2657541228816286
    ...


Which will be useful later when producing minimum-albedo maps. Similarly, we can obtain some percentile of the MCMC results and write it to a file as well:
 
    percentile = 16 # 16% of MCMC results are below this percentile
    percent_file = "MCMC_results_16per.dat"
    ck_lib.mcmc_write_percentile(test_date, chain, burnin, percentile, percent_file)


And, we can similarly continuously append to this file to obtain the 16th percentile for several days' albedo maps. If we want to see what the MCMC results actually look like, we can either plug the obtained albedo map back into the forward model and compare to the raw EPIC data or plot the albedo map via an Eckert IV projection. These 2 methods are both shown here: 
 
    ck_lib.map_into_fwdmod(chain, burnin, day=test_date) 
    ck_lib.map_into_fwdmod(chain, burnin, nsamples=50, day=test_date)

    albmap = ck_lib.mcmc_results(chain, burnin) 
    ck_lib.map_into_eckert(albmap, day=test_date) 


The first line will show only the mean albedo map plugged in to the forward model. Setting `nsamples=50` as in the second line, in addition to showing the lightcurve produced by the mean albedo map, 50 randomly selected albedo maps will also be fed into the forward model and shown. The final line will produce an Eckert IV projection of the albedo map onto Earth. 


The above steps are essentially all carried out by the function `run_all()` in the script `lib_test`. To use this script, just comment out undesired functions in `run_all()` and test away. 


If one completes the above for several days and appends them all to the same file, one can then use the script `cloud_killer.py` to prepare a minimum-albedo map over several days of data. 


## cloud_killer