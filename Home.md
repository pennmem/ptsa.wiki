Welcome to PTSA Wiki

# Prerequisites
To install PTSA on your machine you need the following software on your machine (we tested PTSA on linux and OSX systems):
* python 2.7 - we recommend anaconda or miniconda python distributions from Continuum Analytics  - go to https://www.continuum.io/downloads or http://conda.pydata.org/miniconda.html to download python distribution. 
Note: other python distributions will work as well

The following Python packages will be required to build/run PTSA:

* numpy
* scipy
* PyWavelets
* xarray

To install those dependencies in conda/anaconda python distribution type the following:

    conda install numpy scipy xarray

followed by 

    pip install PyWavelets

In addition to those you will need to make sure you have 
* c and c++ compilers together with appropriate SDK
* swig  - www.swig.org - needed to generate Python bindings for some C++ modules distributed with PTSA

# Installation

To download PTSA you can either clone PTSA repository by typing the following from your shell:

    mkdir PTSA_GIT
    cd PTSA_GIT
    git clone https://github.com/maciekswat/ptsa_new .
    git checkout ptsa_1.0.0

or click the following link:

https://github.com/maciekswat/ptsa_new/archive/ptsa_1.0.0.zip

which will download zipped repository to your machine.

**Notice**: It is a good idea to check the latest version of ptsa using https://github.com/maciekswat/ptsa_new page interface and modify accordingly the call 

    git checkout <latest_branch>

so that it checks out latest branch. Subsequent PTSA version branches will be called _ptsa_1.0.1_, _ptsa_1.0.2_, _ptsa_1.1.0_, etc...


After you downloaded PTSA go to PTSA directory and run the following command

    python setup.py install

This will start the installation process that will involve compilation of fftw library, compilation of c/c++ PTSA extension modules and copying of Python files into '''site-packages''' directory of your python distribution

Assuming everything went OK , at this point you should have PTSA distribution ready to run. 

#Basic PTSA Usage

The following IPython notebook demonstrates how one can use PTSA to build and test memory classifier
[Building Classifier of Good Memory Using PTSA](https://github.com/maciekswat/ptsa_new/blob/master/ptsa/tests/test_classifier_notebook-R1111M-presentation.ipynb)

Please send us your feedback/suggestions


