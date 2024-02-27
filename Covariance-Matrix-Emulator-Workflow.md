This page details the steps required to use `CovNet` to quickly generate covariance matrices.

# Step 1 - Generating a Training Set
`CovNet` has been configured to emulate analytic covariance matrices of the monopole and quadrupole moments of the galaxy power spectrum in redshift space for the BOSS DR12 catalog. The code for generating these matrices was taken from `CovaPT` (https://arxiv.org/abs/1910.02914). If you would like to build an emulator for a different type of covariance, you'll need to provide your own training set to do so. Otherwise, all the scripts needed to build a training set can be found in `CovaPT.py` and `window.py`.

### Covariance window functions
As a first step, you will need to generate FFT kernel files of the given survey sample you want to generate covariance for. You can do this by running 'make_window_function.py' in the scripts directory with `calc_FFTs` set to True.

Next, you will need to calculate the window power spectra used for calculating the super-sample covariance (SSC) term. You can again do this by running 'make_window_function.py', this time setting `calc_SSC_window` to True.

Finally, you can generate the window kernels for the Gaussian covariance term by running `make_window_function.py` with `calc_Gaussian_window` set to True. Within this script, you will also need to specify:
* Your preferred k-bins (this choice will be used in later steps of the workflow, so make sure you're certain!)
* The number of k-modes to sample during window function generation
* The number of processors to run on (the higher, the better!)

This final step can take several hours to complete on a typical desktop, so make sure you run it either on an hpc cluster, or overnight.

### Covariance matrices in bulk
You should now be able to generate an analytic covariance matrix given an input cosmology, which you can check with the `make_single_matrix.py` script. To generate an actual training set, you should run the following script:
```
mpirun -n <N> python -m mpi4py make_training_set.py
```
(Note this step requires you have a working installation of openmpi). This script uses both mpi and python's `multiprocessing` package to generate covariance matrices in parallel. Within this script, you'll need to specify:
* The number of matrices to create (these will be sampled from a Latin hypercube).
* Your preferred k-bins (same as used to generate the window functions).
* The cosmology parameter ranges you wish to sample from. These ranges will be the range your network is valid for.
* the number of processors to use with multiprocessing.

It is **highly** recommended you run this script on hpc resources, as depending on your training set size, this process can take multiple days.

# Step 2 - Training a network
Once you have a training set of covariance matrices, you can start designing an emulator to train! `CovNet` will build a network based off of an input yaml file, an example of which is given in the `config-files` directory. Current accepted types of architecture are "MLP", aka a network composed of several ResNet blocks stacked together, or "MLP-T," which adds a transformer block to the previous option. If you would like to experiment with different kinds of networks, you can add custom blocks and architectures to `Blocks.py` and `Emulator.py`.

This repository has several scripts designed to train covariance emulators you can use. 
* To train a single network with some configuration of hyperparameters, simply run `train_emulator.py` with the desired choices of learning rate, optimization scheme, network config file, etc.
* To investigate the impact of your training set size on performance, you can run `optimize_datasize.py`. This script will train a series of networks of a given configuration, but with a varying training set size.
* To optimize the transformer block of your network, you can run `optimize-transformer.py`. This script will vary several transformer block parameters to determine the optimal state for your specific case.

A worked-out example of this process is also given in `TIMESTEP covariance emulator demo.ipynb` in the notebooks directory.