Here we discuss how to make the redshift map once the transfer function has been built. This module should only be used once the deep and wide SOMs are acceptable and once the simulations have been generated and classified by the SOMs. 

# Initialize a `PZC` object

```
from PZC import PZC, load_PZC

wideSOM_res = 10
deepSOM_res = 10
pzc = PZC('path/to/simulations.fits', 'path/to/redshift_catalog.fits', 'path/to/output/', wideSOM_res, deepSOM_res)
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