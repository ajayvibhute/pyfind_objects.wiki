# General Overview:
The find_object package performs clustering to find sources in the science file with lowest frequency. Once, the sources are detected, using the information about the sources, intensity for that source in other frequency is computed. The procedure is repeated for all the frequencies. The package also provides methods to plot image, save source catalog, plot source spectrum, save source spectrum. 

# Flow chart:
![Flow chart](https://docs.google.com/drawings/d/e/2PACX-1vTBbJnpff4e7KdTC8sRuELNWcDkFjnSR86KOEdw8Im-_exb7c1Ha_D6ti7Kakxefo94N6brQ9uA4eX_/pub?w=960&h=720)
# Clustering Algorithm:
The clustering algorithm groups all the pixels within certain distance, having intensity (also referred as flux) more than threshold * RMS. The procedure starts by flagging all the pixels above the threshold * RMS. The flagged pixels are now provided as an input to the clustering algorithm. The algorithm first checks if any cluster is already exists or not. If no cluster exists, then a new cluster with the current point as a center is created. If cluster/s exists, then the distance of the point from the center is computed. The pixel is added to the current cluster if distance is less than the distance threshold. The procedure is repeated for all the clusters. If the pixel is not added to any of the cluster then a new cluster is created. Two types of distances are computed, Euclidean and Celestial. The Celestial distance computation involves more arithmetic operations so it is slower as compared to the Euclidean distance computation.   

![](https://docs.google.com/drawings/d/e/2PACX-1vTYq6TmurBBd1nF4PUSF6vW6qhVF2nK6JvB762olP4oWo4MXJ5TGWjTlC2-3j3YyqGJ9JycpVzGqqyJ/pub?w=960&h=720)


# Classes and their roles
The package is mainly divided into four classes,

* ##  ImageFile: 
It is top level class and interfaces with users. The class provides functionality to accept the user inputs, process the images, compute spectral index, save source catalog, plot images and spectra. The class also provides the functionality to cleanup the clusters. 
List of methods:
1. input() accepts the input file from user
2. init_images(): Initializes the input images
3. cleanup_clusters(): Removes the cluster with lower number of points in it
4. plot_spectra(): Plots spectrum of the source
5. save_spectra(): Saves the source spectrum
6. save_source_catalog(): Saves the source catalog 
7. compute_spectral_index(): Computes the spectral index by fitting a power-law model to the computed source flux 
8. process(): The process function mainly calls init_images to read the images, perform clustering followed by merging and cleanup of the cluster.
9. plot_image(): Plots the image and detected cluster on top of it





