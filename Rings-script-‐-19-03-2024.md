# Rings update
Looking at the distance histogram, we decided to start using a bin size of 200, which resulted in 15 rings.

Below is a picture showing the 15 rings, highlighted with arbitrary colors to make them visible.

![histogram for bins](https://github.com/napolitanodst/RGdist/assets/125889235/2db5805c-5679-400c-b70e-32bef972cb23)
![Screenshot 2024-03-19 105705](https://github.com/napolitanodst/RGdist/assets/125889235/696b1c4a-b2ec-42ce-a9f2-00a271d61024)


What are we aiming to do? We're interested in calculating the average expression of each gene within these rings (script _[here](https://github.com/napolitanodst/RGdist/blob/main/rings.R)_). This is intended to enhance visualization clarity and provide a statistical approximation and correction. We computed the average expression for each gene by tallying the number of times a gene is present in a ring (excluding zeros). The resulting matrix is in the form of Gene by Ring, and we will compute the correlation using this new data.

Before computing the correlation, it's important to note that <code>7,154 genes out of 16,186</code> have been removed using our filters.

