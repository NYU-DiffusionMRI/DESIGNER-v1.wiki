DESIGNER.py is a python script that performs complete diffusion weighted image processing. It uses libraries from FSL (https://fsl.fmrib.ox.ac.uk/fsl/fslwiki), mrtrix3 (http://www.mrtrix.org/), and MATLAB to perform DWI processing. We highly recommend making sure that you are using the most up to date versions of both FSL and mrtrix3, since DESIGNER makes use of recent updates to both software packages. DESIGNER does image denoising, Gibbs artifact correction, Rician bias correction, EPI distortion correction, Eddy current correction, motion correction, B1 bias field correction, outlier rejection, and Tensor fitting. This script will run on either Linux or Mac OS X as long as the shell environement is set up correctly. 

Users interested in running DESIGNER should follow the following steps:



1.  Clone or download our main repositpry - Diffusion-Kurtosis-Imaging, which includes DESIGNER.py as well as its supporting MATLAB functions. We also rely on Matlab tools for Nifti and Analyze Images (https://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image)

2.  Set up the python engine for matlab: 
     ``` bash
     cd "matlabroot/extern/engines/python"
     python setup.py install
     ```

3.  Link the mrtrix3.py setup module to the designer/bin as explained in detail in the [mrtrix3 external module documentation]:
     ``` bash
     ln -s <path/to/mrtrix3>/bin/mrtrix3.py <path/to/DESIGNER>/bin
     ```
    If designer is installed on a file system that does not allow symbolic links, you can also directly copy this file to the designer/bin directory.
    ``` bash
     cp <path/to/mrtrix3>/bin/mrtrix3.py <path/to/DESIGNER>/bin
    ```

4. Add designer to your PATH variable by adding the line
   ``` bash
     export PATH="<path/to/DESIGNER>/bin:${PATH}"
   ```
    to the bash profile or by changing the working directory to `<path/to/DESIGNER>` and running `<path/to/mrtrix3>/set_path`

4.  You may also need to set the permissions of the designer binary file:
    ``` bash
     chmod a+x <path/to/DESIGNER>/bin/designer
    ```

If we assume designer and mrtrix3 have both been installed in the home directory, then the following example script will configure the designer installation. 
    ``` bash
     cd "/usr/local/MATLAB/R2019A/extern/engines/python"
     python setup.py install

     ln -s ~/mrtrix3/bin/mrtrix3.py ~/DESIGNER/bin

     cd ~/DESIGNER
     ../mrtrix3/set_path

     chmod a+x ~/DESIGNER/bin/designer
    ```


Designer has a large number of options. designer usage can be viewed by running ``designer`` or ``python DESIGNER.py -help``. An example call to DESIGNER.py is shown below (dwi1,2,and 3 are hypothetical diffusion datasets).

```
designer dwi1.nii.gz,dwi2.nii.gz,dwi3.nii.gz designer_params \
-denoise -extent 5,5,5 \
-degibbs \
-rician \
-eddy -rpe_pair dwi_rpe.nii.gz -pe_dir AP \
-DTIparams -DKIparams -WMTIparams -fit_constraints 0,1,1 -outliers -akc
```