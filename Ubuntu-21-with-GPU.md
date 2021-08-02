1. Since Ubuntu 21 ships with NVIDIA's proprietary binary display drivers, the installation is a bit simpler than earlier versions. Ensure you tick the box allowing for Third-Party Software during the OS installation. 

2. Install [anaconda](https://www.anaconda.com).

3. Create a new environment for pixplot:

`conda create --name pixplot python=3.7` 

`conda activate pixplot`

4. Install the CUDA toolkit and cudNN:

`conda install cudatoolkit=11`

`conda install -c anaconda cudnn`

`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/[user_name]/miniconda3/envs/pixplot/lib/`

5. Install `pixplot` and supporting packages:

`pip install https://github.com/yaledhlab/pix-plot/archive/master.zip` 

`pip install tensorflow-gpu` (This adds in the GPU-accelerated version)

`pip install cmake==3.18.4` (This is needed for the below two packages, MulticoreTSNE and hdbscan.)

`pip install MulticoreTSNE hdbscan` (These are difficult to install on Windows, but easy on Ubuntu.)

(If you're upgrading an existing conda environment, and encounter a problem importing hdbscan, try:
`pip install hdbscan --no-build-isolation --no-binary :all:`)

`pip install image_datasets`  (a helper utility to easily grab pixplot-ready datasets)

6. Get a sample dataset:

`python`

`import image_datasets`

`image_datasets.oslomini.download()`

(now exit python via `quit()` or <kbd>CTRL</kbd>+<kbd>D</kbd>)

7. Test the installation:

`time pixplot --images="datasets/oslomini/images/*.jpg" --metadata="datasets/oslomini/metadata/metadata.csv" --shuffle`

In another terminal window, you can run `watch -n 0.1 nvidia-smi` to monitor how TensorFlow uses your GPU.

