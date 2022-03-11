1. This was tested on macOS Monterey (12.2.1)

2. Install [Miniforge](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh) for Apple Silicon. (See [project page](https://github.com/conda-forge/miniforge/) for more info.)

3. Create a new environment for pixplot:

`conda create --name pixplot python=3.9`

`conda activate pixplot`

4. Install the required packages for Apple's support of Tensorflow on the M1 chip:

`conda install -c apple tensorflow-deps` 

`pip install tensorflow-macos`

`pip install tensorflow-metal`

5. Clone `pixplot`:

`git clone https://github.com/YaleDHLab/pix-plot.git` 

6. Adjust the `install_requires` section of `setup.py` to read as follows:

```
  install_requires=[
    'cmake',
    'Cython',
    'glob2',
    'h5py',
    'iiif-downloader',
    'numpy',
    'Pillow>=6.1.0',
    'pointgrid>=0.0.2',
    'python-dateutil>=2.8.0',
    'scikit-learn',
    'scipy',
    'six',
    'tqdm',
    'umap-learn',
    'yale-dhlab-rasterfairy>=1.0.3',
    'yale-dhlab-keras-preprocessing>=1.1.1',
    'matplotlib'
  ],
```
7. Run `python setup.py install`

8. Optional steps past this point:

`pip install image_datasets`  (a helper utility to easily grab pixplot-ready datasets)

6. Get a sample dataset:

`python`

`import image_datasets`

`image_datasets.oslomini.download()`

(now exit python via `quit()` or <kbd>CTRL</kbd>+<kbd>D</kbd>)

7. Test the installation:

`time pixplot --images="datasets/oslomini/images/*.jpg" --metadata="datasets/oslomini/metadata/metadata.csv" --shuffle`

In another terminal window, you can run `watch -n 0.1 nvidia-smi` to monitor how TensorFlow uses your GPU.

## Optional: Installing HDBScan

`sudo apt install build-essentials`

`pip install hdbscan`

`pip install numpy==1.20` (pip may complain this is incompatible with Tensorflow, but it seems to work fine, at least with Tensorflow 2.5)

