# Installing conda

If you are unfamiliar with running Python programs, a great starting point is to use **conda**. Conda provides easy access to program packages, and allows for virtual environments to be created to ensure compatibility of programs within these environments.

Conda is available on all operating systems, and can be obtained as the main ***Anaconda distribution*** or as ***Miniconda***. The main distribution comes with most packages that annotarium relies upon, however there may be licensing constraints since it makes use of packages that are part of the official Anaconda channel. Miniconda, on the other hand, avoids the use of packages on this channel and, if you stick to community channels like **conda-forge** or **bioconda**, you can use conda without licensing concerns. Refer to the [Anaconda FAQ](https://www.anaconda.com/pricing/terms-of-service-faqs) site if you think there's any chance this might apply to you.

For help with installing this, see the [Anaconda documentation](https://www.anaconda.com/docs/getting-started/getting-started).

# Setting up a conda environment for annotarium

First, configure your conda channel to ensure that you are obtaining public channel packages, and avoid any licensing issues. This may not be a concern for you, but if it's just as easy, why not?

```
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

Now, run the below command to set up a new environment for running annotarium.

```
conda create -n annotarium python -y
conda activate annotarium
```

For now, we just want a blank environment containing Python. We will build on this shortly.

# Validating Python installation

At this point you should have a working Python installation. In your command terminal, if you enter:

`python --version`

You should see some message akin to:

`Python 3.X.X`

You should make sure your Python version is `3.11` or higher, as annotarium has not been validated to be compatible with older versions.

# Installing Python prerequisites

The next step is to install the Python packages as listed [on the main README page](https://github.com/zkstewart/annotarium?tab=readme-ov-file#prerequisites). The below command should do this all automatically.

```
conda install biopython numpy pandas -y # conda-forge
pip install setuptools
pip install ncls
```

# Obtaining annotarium

Now that you have an environment ready to run annotarium, we need to obtain the software. You can do that by going to a location you'd like to store annotarium's code, then cloning the repository like:

```
git clone https://github.com/zkstewart/annotarium.git
```

As a collection of Python scripts, you do not need to compile the software.

# Validating annotarium installation

At this point, annotarium should be available to run. You can check this by requesting help information from each annotarium script. To begin, do the below:

```
cd annotarium
python annotarium.py -h
```

You should see a message which begins with:

`usage: annotarium.py [-h] [-v] {fasta,gff3} ...`

# Anything else?

If you see some other message when asking for program help information, make an issue in this repository and I will give you some guidance on what might be going wrong.

Otherwise, you are now ready to use annotarium! Feel free to start on that immediately, or go to the [Using annotarium](https://github.com/zkstewart/annotarium/wiki/Using-annotarium) page if you need some guidance on how to do this.
