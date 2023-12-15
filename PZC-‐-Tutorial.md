Here we will go through how to use this guthub to make a gaussian transfer function (with information on how to make balrog transfer functions below). 

# Preliminaries

In order to instantiate a `PZC` object, you must have a trained deep and wide SOM (as described in the [methodology section](https://github.com/danecross/SOM-photoz-BFD/wiki/PZC-%E2%80%90-Methodology)). Loading a previously trained SOM should look something along the lines of the following: 
```
from SOM import load_SOM

wide_SOM = load_SOM('path/to/saved/wide/SOM.pkl')
deep_SOM = load_SOM('path/to/saved/deep/SOM.pkl')
```

# Import Statement

To make a `PZC` object, import the appropriate library:

```
from PZC import *
```

# Creating a `PZC` Instance

```
pzc = PZC(wide_SOM, deep_SOM, '.', 'path/to/cov_err_map.pkl')

```
