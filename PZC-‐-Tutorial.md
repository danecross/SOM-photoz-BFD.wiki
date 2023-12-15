Here we will go through how to use this guthub to make a gaussian transfer function (with information on how to make balrog transfer functions below). 

# Preliminaries

In order to instantiate a `PZC` object, you must have a trained deep and wide SOM (as described in the [methodology section](https://github.com/danecross/SOM-photoz-BFD/wiki/PZC-%E2%80%90-Methodology)). Loading a previously trained SOM should look something along the lines of the following: 
```
from SOM import load_SOM

wide_SOM = load_SOM('path/to/saved/wide/SOM.pkl')
deep_SOM = load_SOM('path/to/saved/deep/SOM.pkl')
```

# Creating a `PZC` Instance

To make a `PZC` object, import the appropriate library:

```
from PZC import *

pzc = PZC(wide_SOM, deep_SOM, 'path/to/save/outputs/', 'path/to/cov_err_map.pkl')
```

> *Note on the covariance/error map:* the covariance / error map should be a healpix map where each pixel is the average measured error for all of the galaxies within the pixel (in other words, a numpy 2d array with shape (`npix`, `n_widebands`)). If the map is an average of the errors (not the covariances) set the `use_covariances` flag in the above function call to `False`. 

# Running the Simulations

In order to generate the simulations, call:
```
pzc.generate_realizations()
```

Full options for this function call are detailed in the [PZC function library](https://github.com/danecross/SOM-photoz-BFD/wiki/PZC-%E2%80%90-Function-Library).

This will make a simulated wide field catalog from the deep data and the covariance / error map provided. This step takes on the order of hours for ~100 realizations and 10^5 deep galaxies. Once it has been run, the simulations are stored in the output directory specified at instantiation, called `simulations.fits`. Note that this will be a file ~`n_realizations` (default is 100) times larger than the input deep field catalog, so manage the storage accordingly. To reload the simulations use this function call:

```
pzc.load_realizations()
```

# Getting the Redshift Distributions for Wide Data

Now that we have the simulations, we can make the transfer function and calculate wide data redshift mapping. To do this:
```
pzc.make_redshift_map()
```

Full options for this function call are detailed in the [PZC function library](https://github.com/danecross/SOM-photoz-BFD/wiki/PZC-%E2%80%90-Function-Library).

# Saving the results

To save the redshift mapping:
```
pzc.save('path/to/save/files/')
```

This will save the object to the output path specified in the arguments.  