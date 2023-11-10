
### **`SOM.__init__(resolution, train_cat, validate_cat, analysis_output_path=None)`**

Initializer for a `SOM` object. 

Arguments:
- `resolution` (`int`): the square side size of the SOM
- `train_cat` (`str`): path to the randomly selected catalog for training the SOM
- `validate_cat` (`str`): path to the randomly selected catalog for validating the SOM
- `analysis_output_path` (`str`, optional): directory to save analysis outputs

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

### **`SOM.get(statistic, colname=None):`**

### **`SOM.save(savepath='.')`**

### **`load_SOM(savepath)`**

