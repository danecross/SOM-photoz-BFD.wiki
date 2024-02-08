
### **`SOM.__init__(resolution, train_cat, analysis_output_path=None, col_fmt="Mf_", cov_fmt="cov_Mf_", err_fmt=None)`**

Initializer for a `SOM` object. 

Arguments:
- `resolution` (`int`): the square side size of the SOM
- `train_cat` (`str`): path to the randomly selected catalog for training the SOM
- `analysis_output_path` (`str`, optional): directory to save analysis outputs
- *col_fmt (str): format for the flux columns the catalog
- *cov_fmt (str): format for the flux covariance columns in the catalog (if errors not covariances, set this value to None)
- *err_fmt (str): format for the flux error columns in the catalog (default None, if flux errors, set this value appropriately)

>Note on flux column names: the `[col/cov/err]_fmt` arguments should denote the beginning of the flux column names. e.g. if the `col_fmt = "EX_FLUX_"` then the column for the g-band should be `"EX_FLUX_G"` or `"EX_FLUX_g"`

Returns: Initialized `SOM` object


### **`SOM.train()`**

Trains a `NoiseSOM` with the training sample specified during initialization.

Arguments: None
Returns: None. Will print a `tqdm` loading bar to keep track of the training progress. 

### **`SOM.load()`**

Loads a trained `NoiseSOM` from the `analysis_output_path` specified during initialization.

Arguments: None
Returns: None. Once this has been run, the user can classify catalogs into the trained SOM. 

### **`SOM.classify(table, num_threads=150, num_inds=100000, savepth=None,
                    flux_fmt=None, err_fmt=None, cov_fmt=None)`**

Classifies the given table into SOM bins. 

Arguments:
- `table` ([`astropy.table.Table`](https://docs.astropy.org/en/stable/table/)): an astropy table of fluxes and errors to classify
- `num_threads` (int): number of multiprocessing threads to use in the classification process
- `num_inds` (int): how many subtables to split the main table into
- `savepth` (str): path to save the array of assignments
- `flux_fmt` (str): format of the flux columns to use for classification
- `err_fmt` (str): format of the flux error columns to use for classification (if covariance is used, leave this as `None`)
- `cov_fmt` (str): format of the flux covariance columns to use for classification (if errors are used, leave this as `None`)

Returns: a list of cell assignments for each entry in the table

### **`SOM.save(savepath='.')`**

Saves the SOM to the specified path.

Arguments:
- `savepath` (str): the path to which to save the SOM file

### **`load_SOM(savepath)`**

Loads a previously saved SOM.

Arguments:
- `savepath` (str): the path to which the SOM was saved
