# Chromagnon
Image correction software for chromatic shifts in fluorescence microscopy.


Acceptable image file formats
-----------------------------
### Reading
* Most microscopy formats (same as ImageJ)

### Writing
* multipage-tiff (imageJ format or ome.tif format)
* DeltaVision (.dv)

How it works
------------
Read the [document](https://github.com/macronucleus/Chromagnon/releases/download/Doc-v0.5/ChromagnonDocumentV090.pdf).

If you prefer, watch the
[movie](https://www.jove.com/v/60800/high-accuracy-correction-3d-chromatic-shifts-age-super-resolution)
by JoVE.

[The full text article](https://www.jove.com/video/60800) describes
in more detail about
sample preparation, software usage, trouble shooting, etc...


Downloads
---------
The ready to use packages are available
[here](https://github.com/macronucleus/Chromagnon/releases)

Example Images
--------------
Example images for testing are available  [(422 MB)](https://github.com/macronucleus/Chromagnon/releases/download/exampleimages/SampleImages.zip)

The source
----------
The source code is written in pure python and works on the following platforms and dependencies.

Platforms successfully tested:
* MacOSX64bit
* Windows64bit
* Linux Ubuntu, CentOS(6)

Dependencies:
* `python`
* `Priithon` (https://github.com/macronucleus/priithon; includes imgio and ndviewer)
* `numpy`
* `scipy`
* `chardet` or `charset-normalizer` (optional for GUI)
* `wxPython` (optional for GUI)
* `PyOpenGL` (optional for GUI)
* `pyFFTW` (optional for fast Fourier transform)
* `tifffile` (optional for reading/writing tiff)
* `nd2` (optional for reading Nikon nd2 file)
* `czifile` (optional for reading Zeiss czi file)
* `oiffile` (optional for reading Olympus oif/oib file)
* `readlif` (optional for reading Leica lif file)
* `javabridge` (optional for reading more image file formats)
* `python-bioformats` (optional for reading more image file formats)
* `lxml` (optional for reading more image file formats)
* `Java Development Kit` (optional for reading more image file
formats)

Installation from source
--------------------
```
conda -c conda-forge install numpy scipy wxpython pyopengl pyfftw
pip install git+https://github.com/macronucleus/tifffile.git
pip install git+https://github.com/macronucleus/priithon@master
pip install git+https://github.com/macronucleus/Chromagnon@master
```
The forked tifffile (macronucleus/tifffile) is required to write ome.tif files.
Priithon is not available on PyPI, so install it before Chromagnon.

For development, clone both repositories and install them in editable mode:
```
pip install -e ./priithon -e ./Chromagnon
```

How to cite
----------
Please cite our paper:

1. [Matsuda, Schermelleh, Hirano, Haraguchi, Hiraoka, 2018 "Accurate and fiducial-marker-free correction for three-dimensional chromatic shift in biological fluorescence microscopy"  Sci Rep 8:7583](https://www.nature.com/articles/s41598-018-25922-7)

2. [Matsuda, Kojin, Schermelleh, Haraguchi, Hiraoka, 2020 "High-Accuracy Correction of 3D Chromatic Shifts in the Age of Super-Resolution Biological Imaging Using Chromagnon." J. Vis. Exp. (160), e60800](https://www.jove.com/video/60800)

Authored and maintained by Atsushi Matsuda.

License
----------
Chromagnon is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 2 of the License, or (at your option) any later
version (SPDX: `GPL-2.0-or-later`). The text of version 2 is in
[LICENSE.md](LICENSE.md).

Chromagnon is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU General Public License for more details.
