DESIGNER.py is a python script that performs complete diffusion weighted image processing. It uses libraries from FSL (https://fsl.fmrib.ox.ac.uk/fsl/fslwiki), mrtrix3 (http://www.mrtrix.org/), and MATLAB to perform DWI processing. We highly recommend making sure that you are using the most up to date versions of both FSL and mrtrix3, since DESIGNER makes use of recent updates to both software packages. DESIGNER does image denoising, Gibbs artifact correction, Rician bias correction, EPI distortion correction, Eddy current correction, motion correction, B1 bias field correction, outlier rejection, and Tensor fitting. This script will run on either Linux or Mac OS X as long as the shell environement is set up correctly. 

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
4.  Gibbs correction is currently implemented using "unring" (https://bitbucket.org/reisert/unring). This function must be downloaded and compiled using either the matlab mex-file or using fsl-source libraries. If compiling with mex in matlab, the command is ``mex ringRm.cpp -lfftw3 -compatibleArrayDims``. the location of the unring executable you want to use (either matlab or fsl) should also be added to the environment PATH variable:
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
5.  IRWLLS outlier detection is performed using a script from University of Antwerp -
 irlls.m (http://visielab.uantwerpen.be/sites/default/files/research_topic_files/irlls_0.zip). If you intend to use the -outliers option, this matlab script should be downloaded and added to the Diffusion-Kurtosis-Imaging directory before running designer.

Designer has a large number of options. DESIGNER.py usage can be viewed by running ``python DESIGNER.py`` or ``python DESIGNER.py -help``. An example call to DESIGNER.py is shown below (dwi1,2,and 3 are hypothetical diffusion datasets).

```
python DESIGNER.py dwi1.nii.gz,dwi2.nii.gz,dwi3.nii.gz designer_params \
-denoise -extent 5,5,5 \
-degibbs fsl \
-rician \
-prealign -eddy -rpe_pair dwi_rpe.nii.gz -pe_dir AP \
-b1correct \
-DTIparams -DKIparams -WMTIparams -fit_constraints 0,1,1 -outliers
```