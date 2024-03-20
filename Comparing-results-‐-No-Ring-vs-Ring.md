Today, I conducted all previous RGdist analysis, but considering the 15 rings. Specifically, I computed the correlations (and p-values) between the new expression values and the distance. For distances, the mean between the innermost and outermost radiiwas computed for each ring. Subsequently, to validate the new results, we ranked the p-values and generated the boxplot below, which shows the ranks of the ground truth genes. 
We observed that approximation with the rings yielded inferior results, although the median before batch correction closely resembled results without the rings. The major issue arises with batch-corrected data, where the distribution significantly deteriorates. 

![Boxplot - rings](https://github.com/napolitanodst/RGdist/assets/125889235/3233e2ec-ec03-4072-b62c-b067932802cd)


`Now, we need to vary the parameters slightly to understand their impact. We have both the number of rings and the minimum number of genes per ring, as well as the minimum number of non-empty rings. We need to evaluate how performance changes based on variation in these parameters.`