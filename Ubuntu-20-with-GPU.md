1. Since Ubuntu 20 ships with NVIDIA's proprietary binary display drivers, the installation is a bit simpler than earlier versions. Ensure you tick the box allowing for Third-Party Software during the OS installation. 

2. Install [anaconda](https://www.anaconda.com).

3. Create a new environment for pixplot:

`conda create --name pixplot python=3.7`

`conda activate pixplot`

4. We'll install an environment-specific version of cudatoolkit, and an accompanying version of [CUDNN](https://developer.nvidia.com/cudnn) via Anaconda  This won't harm your main Ubuntu operating system.

`conda install cudatoolkit=11` 

`conda install -c anaconda cudnn`

5. Install `pixplot` and supporting packages:

`pip install pixplot` 

`pip install MulticoreTSNE hdbscan` (These are difficult to install on Windows, but easy on Ubuntu.)

`pip install image_datasets`  (a helper utility to easily grab pixplot-ready datasets)

6. Get a sample dataset:

`python`

`import image_datasets`

`image_datasets.oslomini.download()`

(now exit python via `quit()` or <kbd>CTRL</kbd>+<kbd>D</kbd>)

7. Test the installation:

`time pixplot --images="datasets/oslomini/images/*.jpg" --metadata="datasets/oslomini/metadata/metadata.csv" --shuffle`

In another terminal window, you can run `watch -n 0.1 nvidia-smi` to monitor how TensorFlow uses your GPU.
----------------------


Installing HDBSCan:
`sudo apt install build-essentials`
`pip install hdbscan`
`pip install numpy==1.20` (pip may complain this is incompatible with Tensorflow, but it seems to work fine, at least with Tensorflow 2.5)

