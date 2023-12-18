Once we have redshift distributions for each wide cell, we can group these cells into tomographic bins, which can be used for weak lensing analyses. The methodology for grouping these cells is as follows for a 4-bin setup:

1. Measure the median redshift of each wide cell redshift distribution
2. Order the wide cells based on this median redshift
3. Remove the lowest-redshift cells until the number of galaxies in the tomographic bin is 1/4th the total number of galaxies in the sample
4. Repeat (3) for all four bins

This code base also allows the user to add a compost bin, the purpose of which is to separate and "throw out" high-dispersion redshift distributions to decrease the overlap between the tomographic bins. The user can input the maximum redshift dispersion to be allowed into normal data, and the rest will be put into the "compost bin."