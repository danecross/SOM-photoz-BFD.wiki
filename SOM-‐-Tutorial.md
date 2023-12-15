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

With this line, a `SOM` has been initialized. This initialization loads the training and validation data, as well as making a `NoiseSOM` instance. 

>*Note on table headers:* the name of the flux and flux error/covariance columns will change between surveys. Also the use of covariances versus errors will change. In this vein, the user can alter the format of the column names and whether to use error or covariances. See the `col_fmt`, `cov_fmt`, and `err_fmt` arguments in the [constructor documentation](https://github.com/danecross/SOM-photoz-BFD/wiki/SOM-%E2%80%90-Function-Library#som__init__resolution-train_cat-validate_cat-analysis_output_pathnone) for further information.

The user can check that it has initialized correctly as follows:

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

If the user has already trained and saved the `SOM`, the `NoiseSOM` object will have been saved in the `analysis_output_path`. To load the `NoiseSOM` model, the user can write:

```
som.load()
```

And the `SOM` object can be used to validate and classify as normal. 

A full example of training and loading is as follows:

```
som = SOM(10, 'path/to/training/data.fits', 'path/to/validation/data.fits', analysis_output_path='analysis/output/path/')
som.train()
```
Once `train` has run, in a new session, the user can run:

```
som = SOM(10, 'path/to/training/data.fits', 'path/to/validation/data.fits', analysis_output_path='analysis/output/path/')
som.load()
```
**Note that this loading process is different from the save/load process below.** This process refers solely to the save/load procedures for the interface between the `SOM` and `NoiseSOM` classes. Below details how to save the full `SOM` object. 

## `SOM` Validation

Now that the SOM has been trained, the user can verify that the training worked using the validation data. To do this:
```
som.validate()
```

Once this function has assigned a wide cell to all of the galaxies in the validate set, it will save a file called `assignments.pkl` to the `analysis_output_path` if specified. If `validate` is called again, it will load those assignments instead of running the classification again. If you want to overwrite the current `assignments.pkl` file, you can instead run:
```
som.validate(overwrite=True)
```

## Tools for plotting validation results

To ease the process of plotting cell aggregates, this module offers some shortcuts. For example, to ensure that the training was effective, the user can obtain color aggregates for each validated cell:

```
mean_g = som.get('mean','Mf_g') 
print(mean_g.shape)
```

> (10,10)

This gives a `somres`x`somres` of the mean g-band value for each galaxy in each `SOM` cell. There are a few options for what aggreagation property you want as well as which column the user wants to aggregate over, detailed [here](https://github.com/danecross/SOM-photoz-BFD/wiki/SOM-%E2%80%90-Function-Library#somgetstatistic-colnamenone).


## Saving and Reloading a `SOM`

In order to save a `SOM` in its current state, run:
```
som.save("path/to/save/SOM.pkl")
```

And to load:
```
som = load_SOM("path/to/save/SOM.pkl")
```


