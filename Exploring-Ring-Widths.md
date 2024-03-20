To conduct our analysis effectively, we need to determine the ideal ring width for grouping spots around injection sites. Since the optimal width is unknown, we must perform some tests. 

1. Gene Inclusion Filtering:

> *  For each gene and each ring width (x), determine the number of spots in which the gene is present within the i-th ring.
> *  Apply a filter to exclude genes present in fewer than 3 spots within a ring. 
> *  Compute the number of genes excluded (y) based on the chosen ring width.

2. Gene Exclusion Threshold:

> * After applying the gene inclusion filter, assess the presence of each gene across multiple rings.
> * Set a threshold requiring genes to be present in at least 5 rings to be included in further analysis.

3. Determine the amount of material excluded based on this threshold.