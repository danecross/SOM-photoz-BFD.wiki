# `TomographicBins` functions

### **`TomographicBins.__init__(self, pzc, outpath, overwrite=False)`**

Constructs `TomographicBins` object.

Arguments
- `pzc` (`PZC`): the `PZC` object with calculated wide cell redshift distributions
- `outpath` (`str`): path for where to save the N(z) `Result`
- `overwrite` (`bool`, optional): option to re-do the wide SOM classification

### **`TomographicBins.make_bins(self, num_tomo_bins, compost_sigma=None, ng_per_bin=None, weights=None)`**

Makes sorts the wide cells into tomographic bins.

Arguments
- `num_tomo_bins` (`int`): number of tomographic bins to generate
- `compost_sigma` (`float`): the maximum allowed sigma into the main tomographic bins (the rest are put into the compost)
- `ng_per_bin` (`list` of `int`): the pre-counted number of galaxies per bin (saves computing time if these are calculated ahead of time)
- `weights` (None): Not implemented yet!

Returns: a `Result` object with the binned wide cells stored. 

# `Result` functions

### **`Result.__init__(self, pzc, binned_WCs, compost_WCs)`**

Constructs a `Result` object. 

Augments:
- `pzc` (`PZC`): the `PZC` object that contains all of the redshift mappings
- `binned_WCs` (`list` of `int`): a 2D list where the first dimension represents each tomographic bin and the second is the wide cell indexes that go in the corresponding tomographic bin
- `compost_WCs` (`list` of `int`): a 1D list of the wide cell indices that are in the compost

### **`Result.calculate_Nz(self, apply_bin_cond=True, weights=None, zmax=6)`**

Calculates the N(z) distribution for each tomographic bin. 

Arguments:
- `apply_bin_cond` (`bool`): flag to apply bin conditionalization
- `weights` (`None`): not implemented yet
- `zmax` (`float`): the maximum redshift for which to make the N(z)'s 

Returns:
A dictionary with integer keys corresponding to each tomographic bin (-1 is the compost bin)

### **`Result.save(self, output_path)`**

Saves the N(z)'s. 

Arguments:
- `output_path` (`str`): the path to save the `Result` object to