
### **`SOM.__init__(resolution, train_cat, validate_cat, analysis_output_path=None, col_fmt="Mf_", cov_fmt="cov_Mf_", err_fmt=None)`**

Initializer for a `SOM` object. 

Arguments:
- `resolution` (`int`): the square side size of the SOM
- `train_cat` (`str`): path to the randomly selected catalog for training the SOM
- `validate_cat` (`str`): path to the randomly selected catalog for validating the SOM
- `analysis_output_path` (`str`, optional): directory to save analysis outputs
- *col_fmt (str): format for the flux columns the catalog
- *cov_fmt (str): format for the flux covariance columns in the catalog (if errors not covariances, set this value to None)
- *err_fmt (str): format for the flux error columns in the catalog (default None, if flux errors, set this value appropriately)

>Note on flux column names: the `[col/cov/err]_fmt` arguments should denote the beginning of the flux column names. e.g. if the `col_fmt = "EX_FLUX_"` then the column for the g-band should be `"EX_FLUX_G"` or `"EX_FLUX_g"`

Returns: Initialized `SOM` object


### **`SOM.train()`**

Trains a `NoiseSOM` with the training sample specified during initialization.

Arguments: None
Returns: None. Once this has been run, the user can run validate and/or classify with other catalogs. 

### **`SOM.load()`**

Loads a trained `NoiseSOM` from the `analysis_output_path` specified during initialization.

Arguments: None
Returns: None. Once this has been run, the user can run validate and/or classify with other catalogs. 


### **`SOM.validate(overwrite=False, num_inds=1000)`**

Classifies the validation data. 

Arguments:
- `overwrite` (`bool`, optional): flag to overwrite the current assignments stored in `analysis_output_path`
- `num_inds` ('int', optional): how many processes to break the input indices into. (default: 1000)

Returns: None. Once this has been run, the user can access the ordered sample with the instance variable `som.grouped_by_cell`. 

### **`SOM.classify(table)`**

Classifies the table into SOM bins. 

Arguments:
- `table`: an astropy table with the same column naming scheme as the validation and training catalogs

Returns: a list of cell assignments for each entry in the table

### **`SOM.get(statistic, colname=None)`**

Gets statistics for galaxies grouped into the same cell.

Arguments:
- `statistic` (str): can be `mean`, `std`, or `occupation`
- `colname` (str, optional): name of the column you want to perform the statistic over. If occupation colname can be left as `None`

Returns:
A `somres`x`somres` numpy array of the aggregated column

### **`SOM.save(savepath='.')`**

Saves the SOM to the specified path.

Arguments:
- `savepath` (str): the path to which to save the SOM file

### **`load_SOM(savepath)`**

Loads a previously saved SOM.

Arguments:
- `savepath` (str): the path to which the SOM was saved
