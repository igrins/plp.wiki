You have to download the current version of pipeline. You may download the most recent tarball of the pipeline package from [the releases page](https://github.com/igrins/plp/releases).
If you are familiar with "git", you can use "git clone" to download the source.

The IGRINS pipeline version v3.0.0 runs in Python 3.11 (note it is currently incompatible with python 3.12).  It is usually run in Linux or MacOS, but might be installable in Windows as well.  For managing python and packages, we recommend using Anaconda (https://anaconda.org) and the channel conda-forge. Although it is not essential, you can create a separate environment for running the PLP.  We recommend using the latest stable releases of Python 3 and the required dependencies below.

The PLP has the following python dependencies:

- numpy
- scipy
- astropy
- matplotlib
- pandas
- simplejson
- astroscrappy (optional, if you want to use cosmic ray rejection   https://astroscrappy.readthedocs.io/en/latest/)


An example of the commands you want to type into the terminal to install the PLP (after installing Anaconda) and set up the various python dependencies.  In this example, we create the environment igrins-plp-env:
```
conda create --name igrins-plp-env --channel=conda-forge python=3.11
conda activate igrins-plp-env
conda install numpy
conda install scipy
conda install astropy
conda install matplotlib
conda install pandas
conda install simplejson
conda install astroscrappy
git clone https://github.com/igrins/plp.git
```