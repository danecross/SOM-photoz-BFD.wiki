Here we will go through how to use this github to make a transfer function from an external simulation engine. 

# Preliminaries

In order to instantiate a `ExternalXfer` object, you must have a trained deep and wide SOM (as described in the [methodology section](https://github.com/danecross/SOM-photoz-BFD/wiki/External-Transfer-Function-%E2%80%90-Methodology)). Loading a previously trained SOM should look something along the lines of the following: 
```
from SOM import load_SOM

wide_SOM = load_SOM('path/to/saved/wide/SOM.pkl')
deep_SOM = load_SOM('path/to/saved/deep/SOM.pkl')
```

# Constructing a `ExternalXfer` object

To make a `ExternalXfer` object, import the appropriate library:

```
from ExternalXfer import *

xfer_fn = ExternalXfer(wide_SOM, deep_SOM, 'path/to/save/outputs/')
```

Note that the column names that correspond to the deep and wide fluxes are by default taken from the respective `SOM`s. If the column names are different, look at the [`ExternalXfer` function library]() to see how to specify them.

# Running the Simulations

In order to classify the simulations from the table, call:
```
xfer_fn.generate_realizations()
```

Full options for this function call are detailed in the [`ExternalXfer` function library]().

This function call will save the deep and wide assignments to the outputs directory specified during initialization of the `ExternalXfer` object. To reload the simulations use this function call:

```
xfer_fn.load_realizations()
```