This class creates a wrapper for the `NoiseSOM` class, which has optimized SOM training for the purposes of determining photometric redshift of galaxies. With this class, one can train and validate `SOM`s for both deep- and wide-field galaxies. This tutorial will cover how to make a single `SOM` instance, but for Photo-Z analyses the user must make two separate instances. 

## Import Statement
```
from SOM import *
```
This imports the whole SOM class as well as the `load_SOM` function. 

## Creating a `SOM` Instance

For this example, we will make a SOM with resolution of 10x10 cells.

```
som = SOM(10, 'path/to/training/data.fits', 'path/to/validation/data.fits')
```

With this line, a `SOM` has been initialized. This initialization loads the training and validation data, as well as making a `NoiseSOM` instance. The user can check that it has initialized correctly as follows:

```
print(som.train_sample)
```

Should print a table object of the training sample. 

### Initializing the `SOM` so as to save the trained model 

If the user wants to avoid having to train the model every time they need to use it, the user can add an optional argument `analysis_output_path` to the initialization argument as follows:

```
som = SOM(10, 'path/to/training/data.fits', 'path/to/validation/data.fits', analysis_output_path='analysis/output/path/')
```

When a `SOM` is initialized like this, when the user runs the training step it will automatically save the trained model to the specified path.

## Training a `SOM` instance

Since the training sample has already been loaded, training the model is as simple as:

```
som.train()
```

### Loading the Trained Sample

If the user 


