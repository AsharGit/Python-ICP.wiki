Welcome to the Python-ICP-6 wiki!

This ICP we use KMeans and PCA for clustering data

**Video for this ICP: https://youtu.be/Ca7iwYcC08U**

## The first task for this ICP is to use KMeans for clustering on our dataset
### We start by reading the csv file and removing null values from our data by replacing them with mean values
![Code](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/null%20data.png)
### Left output showing two variables with null values
### Right output showing no more null values in our data
![Output](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/null%20output.png)
### Next, we use the elbow method to find optimal number of clusters to use for our algorithm
### Code below runs a loop to find the fit using WCSS and then plots the result
![Code](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/elbow%20method.png)
### Looking at the graph, we choose 3 clusters for our algorithm
![Graph](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/elbow%20output.png)
### Finally we are asked to provide a silhouette score for this algorithm
### We build the KMean model by assigning 3 clusters we found from the elbow method and apply a fit
### We can now use prediction to place data points into cluster
![Code](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/silhouette%20score.png)
### We print out our silhouette score
![Output](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/silhouette%20kmean.png)
## Second task asks us to use the same data and use scaling with KMeans and to compare our result
### Scaling algorithm is applied which transforms our data
### KMeans is applied the same as before to our scaled data and we print the silhouette score for the scaled data
![Code](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/scaling%20and%20kmean.png)
### The resultant silhouette score is worse with the scaled data
![Output](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/silhouette%20scale.png)
## Final task of the ICP asks us to apply PCA and KMeans to our data
### We accomplish this by first scaling our data same as before and applying the PCA fit to transform our scaled data
### KMeans is once again applied and the resulting silhouette score is printed
![Code](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/pca%20code.png)
### The silhouette score for the PCA and KMeans data is higher than the scaled data but still slightly worse than normal data with KMeans
![Output](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/silhouette%20pca.png)
## An additional bonus question asks us to visualize the previous cluster and it can be seen below
![Graph](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-6/cluster%20visualization.png)
