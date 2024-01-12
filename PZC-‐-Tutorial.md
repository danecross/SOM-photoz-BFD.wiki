Here we discuss how to make the redshift map once the transfer function has been built. 

# Preliminaries

First, follow the [`GaussianXfer` tutorial](https://github.com/danecross/SOM-photoz-BFD/wiki/Gaussian-Transfer-Function-%E2%80%90-Tutorial) or the [`ExternalXfer` tutorial]() for making the transfer function. The transfer function initialization should look something like this:

```
xfer_fn = xxxxXfer(*args, **kwargs)
```

# Initialize a `PZC` object

Once the transfer function has been initialized, initialize a `PZC` object as follows:

```
from PZC import PZC, load_PZC

pzc = PZC(xfer_fn, 'path/to/output/')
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