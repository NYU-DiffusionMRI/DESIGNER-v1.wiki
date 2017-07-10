DESIGNER.py is a python script that performs complete diffusion weighted image processing. It uses libraries from FSL (https://fsl.fmrib.ox.ac.uk/fsl/fslwiki), mrtrix3 (http://www.mrtrix.org/), and MATLAB to perform DWI denoising, Gibbs artifact correction, Rician bias correction, EPI distortion correction, Eddy current correction, motion correction, B1 bias field correction, outlier rejection, and Tensor fitting. This script will run on either Linux or Mac OS X as long as the shell environement is set up correctly. 

Users interested in running DESIGNER should follow the following steps:



1.  Clone or download our main repositpry - Diffusion-Kurtosis-Imaging, which includes DESIGNER.py as well as its supporting MATLAB functions. We also rely on Matlab tools for Nifti and Analyze Images (https://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image)

2.  Set up the python engine for matlab: 
     ``` bash
     cd "matlabroot/extern/engines/python"
     python setup.py install
     ```

3.  Make sure that mrtrix3 and fsl binaries are correctly sourced in your shell environment PATH viarable:
     ``` bash
     MRTRIXDIR=<path/to/mrtrix3>
     FSLDIR=<path/to/fsl>
     . ${FSLDIR}/etc/fslconf/fsl.sh
     PATH=${FSLDIR}/bin:${PATH}
     PATH=${MRTRIXDIR}/bin:${PATH}
     export FSLDIR PATH
     ```
4.  Gibbs correction is currently implemented using "unring" (https://bitbucket.org/reisert/unring). This function must be downloaded and compiled using either the matlab mex-file or using fsl-source libraries, the location of the unring executable you want to use (either matlab or fsl) should also be added to the environment PATH variable:
     ```bash
     UNRING=<path/to/unring>
     ```
     depending on whether you compile unring using matlab or fsl, do:
     ```bash
     PATH=${UNRING}/matlab:${PATH}
     ```
     or
     ``` bash
     PATH=${UNRING}/fsl:${PATH}
     export PATH
     ```

Designer has a large number of options. DESIGNER.py usage can be viewed by running ``python DESIGNER.py`` or ``python DESIGNER.py -help``