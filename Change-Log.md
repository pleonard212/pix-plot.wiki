## December 2026

### Customizing the viewer
We now support an easier way of changing how the viewer looks, such as the initial layout and the color used to highlight clusters.  See [this page](https://github.com/pleonard212/pix-plot/blob/master/docs/customizing-viewer.md) for details.

### Multi-threaded image processing
We now use 80% of the available cores to create image thumbnails, and the 'atlas' textures that are used in the WebGL viewer. This helps us go from from 46 to 7 seconds (thumbnails) and 173 to 32 seconds (atlasses) on a dataset with 30,000 images. You can specify a higher or lower number of threads with `--n_jobs`.

### Rasterfairy update
Mario Klingemann's [RasterFairy](https://github.com/Quasimondo/RasterFairy) repo has seen some updates recently that fix a [longstanding](https://github.com/Quasimondo/RasterFairy/issues/13) (if occasional) bug where images were moved into long strips, rather than the expected 'gridification' of a scatter plot. In addition, his code now works better with data that's scaled in ways that PixPlot produces. 

For these reasons, we're switching back to his original repo instead of the fork we had created with a few workarounds (such as coonswarp). 

Important note: if you're **__upgrading__** an existing PixPlot environment, remove our older fork first with:

`pip uninstall yale-dhlab-rasterfairy`

If for any reason you didn't do this, you can fix the install with:

`pip install --force-reinstall --no-deps "rasterfairy @ https://github.com/Quasimondo/RasterFairy/archive/610fc842ea196fe5010f3c4786f0d5997528436d.zip"`

We will eventually switch to a PyPI package for RasterFairy when one is available.

### Python versions
We've pinned python in setup.py and our readme file at 3.10 and 3.11, which are the versions that will work currently. We anticipate moving the codebase to compatibility with more current versions of python soon.

### Installation fix
Recent versions of `setuptools` no longer include `pkg_resources`, which caused an error the first time PixPlot ran. We now use Python's `importlib.metadata` instead, and have upgraded `umap-learn` to 0.5.7 for similar reasons.

### Disabling cache now works
PixPlot saves its working files (vectors, atlases, layouts) so repeat runs are faster. However, the `--use_cache` flag needed to be set with a very specific boolean flag that many people missed. You can now force PixPlot to regenerate everything with:

`pixplot --images="images/*.jpg" --no-use_cache`

The old form, `--use_cache False`, produces an error now rather than mistakenly parsing as true.

## March 2026
Small changes to work better on modern OS X (Tahoe etc).  More updates coming soon!

## November 2022
### Automatic hotspots documentation

[Added](https://github.com/YaleDHLab/pix-plot/blob/master/README.md#curating-automatic-hotspots) clarifying language about which clustering method is used for automatic hotspots, and tip for using hdbscan on smaller-scale data.

## March 2022
### Preliminary installation instructions for Apple Silicon (M1) Mac hardware acceleration:

[MacOS 12.2.1 Apple Silicon (M1 chip) with GPU acceleration](https://github.com/YaleDHLab/pix-plot/wiki/MacOS-12.2.1---Apple-Silicon-(M1-chip)-with-GPU-acceleration)

## Sep 17, 2021
### Better Aligned UMAP for exploring hyperparameters

We've seen some great results from running **multiple** UMAP reductions of the 2,048-dimension feature space, and then animating between them.

To recap, you can execute pixplot with a runtime argument such as:

`pixplot --images="images/*.jpg"   --metadata="metadata.csv" --n_neighbors 5 10 20 --min_dist 0.01 0.1`

...which will run UMAP with six different combinations of the [n_neighbors](https://umap-learn.readthedocs.io/en/latest/parameters.html#n-neighbors) and [min_dist](https://umap-learn.readthedocs.io/en/latest/parameters.html#min-dist) hyperparameters. Once this pixplot is built, you can animate between these various reduction states by using the two sliders exposed by clicking on the gear at the top right of your screen.

Part of what makes this feature possible is the [Aligned UMAP](https://umap-learn.readthedocs.io/en/latest/aligned_umap_basic_usage.html) feature of Leland McInnes' package.  This variant way of running multiple dimensionality reductions attempts to minimize the random variation between plural layouts, allowing you to focus on what's actually changing or moving between different hyperparameter settings.

However, we'd noticed the _highest_ value for `n_neighbors` -- regardless of what it was -- sometimes resulted in a blob of a reduction, compared with other values' more interesting layouts.  With [this commit](https://github.com/YaleDHLab/pix-plot/pull/240), we're adjusting how we invoke Aligned UMAP slightly, and we seem to be getting better results for that one highest value of `n_neighbors`. We'd welcome feedback from other folks who are exploring this feature.

## Sep 16, 2021
### Better image picking

With [this commit](https://github.com/YaleDHLab/pix-plot/commit/f46bf838be5cb8277773c7549b758b212d5eefc4), we're enhancing the tools available to users from making considered selections of images from a pixplot visualization.  

First, we've  added the ability to shift-click images to add or remove them from the lasso'd group.  You can use this to draw a big loop around the images you want, and then shift-click to selectively add or remove a few from the group.

Secondly, when you used the lasso to draw a line around a set of interesting images, you could bring up a "light table" view of those images, and use this gridded layout to selectively remove images from a list to be downloaded for other purposes.  However, your choices in removing certain images (a zebra that snuck into a group of horses, for example) weren't reflected in the grouping 'behind' the light table view -- the images you had selected with the lasso originally. Now, they are.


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