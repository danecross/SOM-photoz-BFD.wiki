This pipeline does not have a direct pre-processing module, so the data files must have the correct column names for seamless integration. Below are the input data recommendations. Note that if the columns do not have these names, the names can be set in the options for each module they are used in. 

### Wide Photometric Data
- each flux band has the name: `Mf_[g,r,i,z,etc]` (e.g. for the g band, `Mf_g`)
- each flux covariance band has the name `cov_Mf_[g,r,etc]` (e.g. for the g band `cov_Mf_g`)

### Deep Photometric Data 
- each flux band has the name: `Mf_[g,r,i,z,etc]` (e.g. for the g band, `Mf_g`)
- each flux covariance band has the name `cov_Mf_[g,r,etc]` (e.g. for the g band `cov_Mf_g`)
- the redshift column should be names `Z`

You can check data formatting using the DataValidation module.