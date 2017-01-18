# Welcome to the colloids toolbox wiki

The colloids toolbox was developed during the PhD thesis of [Mathieu Leocmach](http://www.mendeley.com/profiles/mathieu-leocmach/) at [Hajime Tanaka's laboratory](http://tanakalab.iis.u-tokyo.ac.jp/), Institute of Industrial Science, the University of Tokyo. 

Please cite using [![DOI](https://zenodo.org/badge/15620/MathieuLeocmach/colloids.svg)](https://zenodo.org/badge/latestdoi/15620/MathieuLeocmach/colloids)

The main features are 

  * particle tracking from confocal microscopy images 
  * analysis of local structure and dynamics of particles (from simulations or experiments) 

## Installation

  * [Linux](InstallLinux)
  * [Windows](InstallWindows)

## Python

### Particle tracking
  * [Crocker and Grier](https://github.com/MathieuLeocmach/colloids/blob/master/python/colloids/notebooks/CrockerGrier.ipynb)
  * [Multiscale](https://github.com/MathieuLeocmach/colloids/blob/master/python/colloids/notebooks/Multiscale.ipynb) 

## Important bug (Jan 2017)

I have just found an important bug in the particle tracking code you may be using from the command line as
`tracker -L -i myfile.lif -o path/to/coordinates/files`

The subpixel resolution is wrong. I am currently working on fixing it. I apologise if this bug has impacted your research.

This bug does NOT affect later versions of the code: multiscale (C++), MultiscaleBlobFinder (Python) and CrockerGrierFinder (Python).

Despite the bug, pixel resolution is ensured, but the position relative to the pixel is not evenly distributed between -0.5px and +0.5px (rather unevenly between -0.23px and +0.23px).

[How to fix existing data](fixSubpix)