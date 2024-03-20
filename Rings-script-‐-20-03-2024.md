# Update

I identified several errors in the code that were producing inaccurate results. I made the following modifications to correct these issues:

1. Filter Adjustment:
> * Modified the gene count filter to ensure that genes expressed in at least three spots are included, rather than checking if the count in each spot is greater than or equal to three.
> * Implemented a filter to remove genes expressed in fewer than five rings after calculating average gene expression values for each ring.

2. Parallelization Enhancement:
> * Refactored the code to maintain the order of matrix rows during parallelization.
> * Adjusted the division of gene groups to ensure that the original order of rows in the matrix is preserved.

After correcting the code, a total of `2704` genes were removed due to their expression in less than 5 rings.