This is an outline of a basic pipeline for making N(z)'s for a certain dataset. An example script can be found [here](). 

1. Generate `GaussianSims` using the full deep field catalog
2. Train wide SOM (`wide_SOM`)
3. Train deep SOM (`deep_SOM`)
4. Classify Wide Catalog with the `wide_SOM`
5. Classify Deep Catalog with the `deep_SOM`  
6. Classify simulations using `wide_SOM`
7. Match simulations to deep catalog and get their deep classifications
8. Make redshift map with `PZC` object
9. Make tomographic bins with `TomographicBins` object

These can be run one-by-one, but can also be parallelized, as seen here. 