Here we will go through how to use this github to make a gaussian transfer function. 

# Preliminaries

In order to instantiate a `GaussianXfer` object, you must have a trained deep and wide SOM (as described in the [methodology section](https://github.com/danecross/SOM-photoz-BFD/wiki/PZC-%E2%80%90-Methodology)). Loading a previously trained SOM should look something along the lines of the following: 
```
from SOM import load_SOM

wide_SOM = load_SOM('path/to/saved/wide/SOM.pkl')
deep_SOM = load_SOM('path/to/saved/deep/SOM.pkl')
```

# Constructing a `GaussianXfer` object

To make a `GaussianXfer` object, import the appropriate library:

```
from GaussianXfer import *

xfer_fn = GaussianXfer(wide_SOM, deep_SOM, 'path/to/save/outputs/', 'path/to/cov_err_map.pkl')
```

> *Note on the covariance/error map:* the covariance / error map should be a healpix map where each pixel is the average measured error for all of the galaxies within the pixel (in other words, a numpy 2d array with shape (`npix`, `n_widebands`)). If the map is an average of the errors (not the covariances) set the `use_covariances` flag in the above function call to `False`. 

# Running the Simulations

In order to generate the simulations, call:
```
xfer_fn.generate_realizations()
```

Full options for this function call are detailed in the [GaussianXfer function library]().

This will make a simulated wide field catalog from the deep data and the covariance / error map provided. This step takes on the order of hours for ~100 realizations and 10^5 deep galaxies. Once it has been run, the simulations are stored in the output directory specified at instantiation, called `simulations.fits`. Note that this will be a file ~`n_realizations` (default is 100) times larger than the input deep field catalog, so manage the storage accordingly. To reload the simulations use this function call:

```
xfer_fn.load_realizations()
```