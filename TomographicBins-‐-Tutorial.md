# Preliminaries

To instantiate a `TomographicBins` object, you must have a PZC object with the redshift distributions per wide cell calculated (i.e. you must have called `make_redshift_map`). A run through of how to do this is in the [PZC Tutorial](https://github.com/danecross/SOM-photoz-BFD/wiki/PZC-%E2%80%90-Tutorial), but it generally will look something like this:

```
from SOM import load_SOM
from PZC import *

wide_SOM = load_SOM('path/to/saved/wide/SOM.pkl')
deep_SOM = load_SOM('path/to/saved/deep/SOM.pkl')

pzc = PZC(wide_SOM, deep_SOM, 'path/to/save/outputs/', 'path/to/cov_err_map.pkl')
pzc.load_realizations()
pzc.make_redshift_map()
```

Once this has been done we can make tomographic bins.

# Creating a `TomographicBins` Instance

Once a `PZC` instance has been made as above, the following lines will make an object that can calculate various tomographic binnings:

```
from TomographicBins import *

tb = TomographicBins(pzc, "path/to/save/outputs/")
```

# Determining Tomographic Bins

Now that the instance has been created, we can make two types of binning choices: (1) how many bins we want to make and (2) the maximum dispersion for redshift distributions allowed into the main tomographic bins (the rest will be put into the compost bin as detailed in the [Methodology section](https://github.com/danecross/SOM-photoz-BFD/wiki/TomographicBins-%E2%80%90-Methodology). To change the number of bins:

```
nbins = 4 # 1, 2, 3, 5, 6, 7, ...
four_bins = tb.make_bins(nbins)
```

To change the compost threshold:

```
pfive_sigma = tb.make_bins(nbins, compost_sigma=0.5)
```

# Calculating N(z)'s

A call to `make_bins` returns a `Result` object, with which we can calculate the final probability distribution of each tomographic bin (the N(z)). To do perform this calculation:

```
Nzs = pfive_sigma.calculate_Nz(apply_bin_cond=False)
```  

Then to plot the results:

```
for nz in Nzs:
    plt.plot(pfive_sigma.z, Nzs[nz])

plt.show()
```

## Applying Bin Conditionalization

```
Nzs = pfive_sigma.calculate_Nz(apply_bin_cond=True)
```  

## Applying Weights

Coming soon!