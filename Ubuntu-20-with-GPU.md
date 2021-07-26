1. Since Ubuntu 20 ships with NVIDIA's proprietary binary display drivers, the installation is a bit simpler than earlier versions. Ensure you tick the box allowing for Third-Party Software during the OS installation.  We'll also need `cmake`:

`sudo apt-get install cmake`

2. Install [anaconda](https://www.anaconda.com).

3. Create a new environment for pixplot:

`conda create --name pixplot python=3.6` (Tensorflow will not yet work easily with python 3.7)

`conda activate pixplot`

4. Ubuntu 20 ships with CUDA 10.2 already configured if you have an NVidia graphics card. But we need to add support for [CUDNN](https://developer.nvidia.com/cudnn) via Anaconda, and we'll actually be installing a slightly older variant of CUDA (10.1) specific to your virtual environment. This won't harm your main Ubuntu operating system.

`conda install cudatoolkit=10.0` 

`conda install -c anaconda cudnn`

5. Install `pixplot` and supporting packages:

`pip install pixplot` (will install the CPU version of TensorFlow, probably version 2.2 as of June 2020)

`pip install tensorflow==1.14.0` (This will get you on a version of TF that is known good)

`pip install tensorflow-gpu==1.14.0` (This adds in the GPU-accelerated version)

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

