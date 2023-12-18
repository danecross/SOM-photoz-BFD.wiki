
### **`PZC.train()__init__(self, wide_SOM, deep_SOM, outpath, sky_cov=None, n_realizations=100, deep_flux_col_fmt="Mf_", use_covariances=True)`**

Constructor for PZC class. 

Args:
- wide_SOM (SOM): trained wide SOM object
- deep_SOM (SOM): trained deep SOM object
- outpath (str): the directory to which we save all results
- sky_cov (str, optional): path to the sky covariances used to generate the gaussian xfer function
- n_realizations (int, optional): how many wide realizations for each deep field galaxy
- deep_flux_col_fmt (str, optional): the format of the flux column to be used for wide field simulations. `deep_SOM.validation_sample` should have columns that begin with this argument.
- use_covariances (bool, optional): if True, the covariance map is indeed made of covariances, if False, just pure errors

*Note on covariance input: should be a pickled, a numpy matrix with dimensions (npix,4)`

### **`PZC.generate_realizations(self, mask_SN=(7,200))`**

Get/generate the wide map realizations for making the transfer function.

Arguments
- mask_sn (tuple of floats, optional): Signal-to-Noise cuts for simulations

Output: Saves the simulated catalog to the outpath in an `astropy` table format called `simulations.fits`

### **`PZC.load_realizations(self, alternate_save_path=None)`**

Loads the wide-field realizations that were previously generated.

Arguments:
- alternate_save_path (str, optional): if not None, will load the simulations table specified. If left to default value, will load the `simulations.fits` file in the save path.

### **`PZC.make_redshift_map(self, weights=None, zmax=4)`**

Calculates p(z|chat) (after the simulations have been created). 

Arguments:
- weights (, optional): Not Implemented Yet. 
- zmax (float, optional): the maximum redshift cutoff to use


### **`PZC.save(self, savepath='.')`**

Saves the PZC path.

Arguents:
- `savepath` (str): directory to save the object files

>Note: saves wide/deep SOM


### **`load_PZC(savepath)`**

Loads a saved PZC object from the path specified by `savepath`.
