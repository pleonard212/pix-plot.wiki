## Aug 19, 2021
### Optional "Demonstration" mode available

We've added a feature to allow for an automated "tour" through a pixplot visualization.  Adding `#demo` to the end of any pixplot url, for example:

http://pixplot.yale.edu/v2/attract-mk/#demo

... will, after a few seconds, begin a tour through the hotspots that exist in the visualization.  The camera will zoom in and out of each hotspot, and show a few representative images from each.  The timing of the demonstration mode is customizable by looking at this section of the code:

```
  this.delays = {
     initialize: 60000, // ms of inactivity required to start attract mode
     layoutChange: 4000, // ms of inactivity between zooming out and changing layout
     clusterZoom: 4000, // ms between changing layout and flying to a cluster
     beforeLightbox: 4000, // ms after zoom until we show the lightbox
     betweenLightbox: 3000, // ms between images in the lightbox
     afterLightbox: 2000, // ms after closing lightbox until next view
   }
```

Visualizations built with pixplot after [this commit](https://github.com/YaleDHLab/pix-plot/commit/2519dee9e684f870c4a74998ecab7f64a9d626e5) will have the demo option available, but disabled by default.  Add `#demo` on to the end of a URL to activate the demonstration mode.

## Jul 21, 2021
### CUDA-accelerated UMAP
We now support [rapids.ai](https://rapids.ai/)-accelerated UMAP dimensionality reduction, greatly reducing the time necessary to embed the 2,048-dimensional space into two dimensions.  Here is a comparison of regular (umap-learn) and cuda-accelerated (rapids.ai) UMAP on the same dataset:

```
-----
oslo no hyperparameters regular umap:
2021-07-20 16:18:44.520148: Creating UMAP layout
2021-07-20 16:19:08.822013: Creating umap pointgrid
=	24 seconds
-----
oslo no hyperparameters rapidsai umap:
2021-07-20 17:21:41.096082: Creating UMAP layout
2021-07-20 17:21:43.098537: Creating umap pointgrid
=	2 seconds
```
Due to the complexities of rapids.ai, we recommend setting up a conda environment as detailed on their [setup page](https://rapids.ai/start.html#get-rapids).  Pixplot, which now uses TensorFlow 2.x (see below) can be set up in this conda environment and will automatically use gpu acceleration if the rapids.ai libraries are present and importable.

## Jul 20, 2021
### Migrating to TensorFlow 2.0

Pixplot now uses TensorFlow 2.x instead of 1.x.  This will allow us to take advantage of newer GPUs, such as NVIDIA's 30x0 series, as well as gpu acceleration at other stages in our pipeline.

This shift does mean we have deprecated the TF1.x-based OpenPose support.  We're looking at building a more robust framework for multiple kinds of specialized neural networks -- poses, faces, car makes, etc -- and hope to have some wiki pages about how to integrate these networks soon.