System requirements for alphaMELTS for MATLAB
=============================================

alphaMELTS for MATLAB is currently developed using R2023b for Apple Silicon and R2021b for other platforms but older and newer versions should work also. It is helpful to have alphaMELTS 2 (and easyMelts) installed for the same version i.e. Mac, Linux, or native Windows. On *Mac* we try to support the three most recent macOS versions.

alphaMELTS for MATLAB requires a C compiler (or at least the C runtime libraries) be installed. If you have Xcode installed, and it is up to date, this will work. If you do not have Xcode you do not need to install it, and you probably don't want to as it is huge(~10 GB)! Instead install just the Command Line Tools, which are < 1 GB; you will get some warnings when you run alphaMELTS for MATLAB, but they are harmless and can be suppressed. To install see [Install Xcode Command Line Tools](https://mac.install.guide/commandlinetools/4.html) and then see [Mex on macOS without Xcode](https://gist.github.com/martinandersen/1fea529ec04885c63477ccb944394494) to tell MATLAB that you agreed to the Xcode license; finally, the next time you open MATLAB, type `mex -setup C` (you need only do these steps once).

alphaMELTS for MATLAB also uses the [GNU Science Library](https://www.gnu.org/software/gsl/) (GSL). For *Mac* the file is most easily installed via [Homebrew](https://brew.sh/): install Homebrew as directed on the homepage (or see below for M1/M2/M3 chip Macs) and then type `brew install gsl` at the Terminal command line. It can also be downloaded directly but this has not been tested with alphaMELTS for MATLAB.

On Apple Silicon, the default install command will install Homebrew to `/opt/Homebrew`. This will work if you have the native version Apple Silicon version of MATLAB, which has been available since R2023b:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

If you have an older version of MATLAB then you need to install the Intel version of Homebrew / GSL using this command:

`arch -x86_64 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

This second command will put the files in `/usr/local`. You can have both versions installed on the same machine.

Installing and updating alphaMELTS for MATLAB/Python
====================================================

Go to Releases, download and expand the appropriate .zip file.

When a new release becomes available, make sure to update Homebrew (`brew update`, then `brew upgrade`). Then simply download the new package and replace the old files.

Starting alphaMELTS for MATLAB
==============================

On *Mac*, you need to open MATLAB from the command line so that messages from the MELTS library are directed to the terminal command line. You can type something like `/Applications/MATLAB_R2021b.app/bin/matlab &` (substitute the MATLAB release that you have, if appropriate) or you can set up an alias so that you don't need to type the whole line each time.

You need to make sure the 'MELTS_Matlab/package' folder (or whatever the folder is called on your system) is in the MATLAB path. There are various ways to do this, including right clicking on the folder and selecting 'Add to Path'. Alterntively, type `addpath('PATH_TO_THE_MELTS_MATLAB_PACKAGE_FOLDER')` substituting the correct path.

Documentation strings within the MELTS...m files have been thoroughly populated for MELTSdynamic and MELTSengine but less so for the other files. You can see brief information on the structure of the MELTS for MATLAB classes by typing something like `help MELTSdynamic` (with or without the '.m') or `help MELTSengine` and then clicking the 'Reference page for ...' links.

Test your installation by running the [tutorial.m](https://github.com/magmasource/alphaMELTS/blob/main/examples/mat/tutorial.m) file in the examples directory.
