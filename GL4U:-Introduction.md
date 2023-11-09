This page details one path to set up the required environment for running the GL4U: Introduction Jupyter Notebooks (JNs). This hands-on training is light enough to be run on a typical laptop. It requires a Unix-like environment and utilizes [conda](https://docs.conda.io/en/latest/) for installing all required tools as detailed below. 

If you try to run this on your computer and run into any issues, feel free to reach out to Amanda (Amanda.M.Saravia-Butler@nasa.gov) for help 🙂

---

#### Page contents

- [Accessing a Unix-like environment](#accessing-a-unix-like-environment)
- [Installing conda](#installing-conda)
- [Creating the needed environment](#creating-the-needed-environment)
- [Downloading and launching the notebooks](#downloading-and-launching-the-notebooks)

---

## Accessing a Unix-like environment

A Unix-like environment is required. 

- On a Mac or Linux, this can be accessed by searching for and opening the "Terminal" app. 
- On a Windows computer, installing the [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install) is required. You can try opening "PowerShell" and running `wsl --install` and following along with the process. After the installation is complete, you would want to open "Ubuntu" on the Windows computer to access your Unix-like environment.

---

## Installing conda

[Conda](https://docs.conda.io/en/latest/) is a package and environment manager, and it is the method used here to setup the required environment to run the Jupyter notebooks. One place you can learn more about conda is [this page at Happy Belly Bioinformatics](https://astrobiomike.github.io/unix/conda-intro), or you can just skip to [this section](https://astrobiomike.github.io/unix/conda-intro#getting-and-installing-conda) and follow the installation instructions. Be sure to start with the `curl` command there that is specific to if you are on a Mac, Windows, or Linux machine (these commands should be run in your Unix-like environment).

After finishing that installation (and there is a "(base)" at the start of your prompt at the command line), the first thing we are going to install with conda is [mamba](https://astrobiomike.github.io/unix/conda-intro#bonus-mamba-no-5), to enable faster installations, by running the following:

```bash
conda install -y -n base -c conda-forge mamba
```

---

## Creating the needed environment

The following command will create a conda environment called "GL4U-Intro-2023", and may take a few minutes to complete:

```bash
mamba create -n GL4U-Intro-2023 -y -c conda-forge -c bioconda -c defaults \
             jupyterlab=4.0.8 \
             notebook=6.4.12 \
             python=3.12.0 \
             bash_kernel=0.9.0 \
             r-irkernel=1.3.2 \
             coreutils=9.4 \
             r-base>=4.3 \
             r-tidyverse=2.0.0 \
             fastqc=0.12.1 \
             multiqc=1.17 \
             jupyter_contrib_nbextensions=0.7.0
```

---

## Downloading and launching the notebooks

Still in our Unix-like environment, running this next code block will download and unpack the lecture slides and JNs into locations in our home directory:

```bash
# downloading notebooks
curl -L -o ~/GL4U-Intro-2023.zip https://figshare.com/ndownloader/files/43102507

# unpacking
unzip ~/GL4U-Intro-2023.zip -d ~/
# that includes:
    # intro-notebooks/
    # intro-lectures/

# removing zip
rm ~/GL4U-Intro-2023.zip
```

Then we can activate the conda environment we created above, and launch the Jupyter notebooks like so:

```bash
# changing into home directory
cd ~/GL4U-Intro-2023

# activating conda environment
conda activate GL4U-Intro-2023

# launching jupyter lab
jupyter lab intro-notebooks/00-intro-overview.ipynb
```

That conda environment will always need to be active (so our prompt should start with "(GL4U-Intro-2023)") if we want to run these Jupyter notebooks.

---
