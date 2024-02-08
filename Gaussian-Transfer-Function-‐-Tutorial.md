Here we will go through how to use this github to make a gaussian transfer function. Note that you do not need to have trained SOMs to make these simulations. 

# Constructing a `GaussianXfer` object

To make a `GaussianXfer` object, import the appropriate library:

```
from GaussianXfer import *

xfer_fn = GaussianXfer('path/to/save/outputs/', 'path/to/cov_err_map.pkl', 'path/to/redshifts/catalog.fits', 'griz')
```

> *Note on the covariance/error map:* the covariance / error map should be a healpix map where each pixel is the average measured error for all of the galaxies within the pixel (in other words, a numpy 2d array with shape (`npix`, `n_widebands`)). If the map is an average of the errors (not the covariances) set the `use_covariances` flag in the above function call to `False`. 

# Running the Simulations

In order to generate the simulations, call:
```
xfer_fn.generate_realizations()
```

Full options for this function call are detailed in the [GaussianXfer function library](https://github.com/danecross/SOM-photoz-BFD/wiki/Gaussian-Simulations-%E2%80%90-Function-Library).

This will make a simulated wide field catalog from the deep data and the covariance / error map provided. This step takes very little time to run, but it does not classify the simulations. Once it has been run, the simulations are stored in the output directory specified at instantiation, called `simulations.fits`. Note that this will be a file ~`n_realizations` (default is 100) times larger than the input deep field catalog, so manage the storage accordingly. To reload the simulations use this function call:

```
xfer_fn.load_realizations()
```