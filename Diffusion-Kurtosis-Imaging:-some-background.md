# Diffusion Kurtosis Imaging:
The sensitization of a MR image to the molecular diffusion is called diffusion-weighted MRI (or
diffusion MRI, dMRI). Statistically speaking, the signal intensity of each voxel in a
diffusion MR image depends on the displacement probability distribution function
(PDF) of water molecules captured in the imaged volume. The knowledge of that
displacement PDF would provide information about the geometry of the underlying
tissue microstructure, at scales much smaller than the imaging resolution. For
example, in fibrous tissue, water molecules tend to diffuse more along the fibers,
enabling researchers to obtain information about the orientation and integrity of the
underlying tissue. Unfortunately, due to hardware limitations and time constraints,
the full displacement PDF can generally not be computed. However, the cumulant
expansion of the diffusion-weighted signal allows for extracting several statistics from
that PDF. Indeed, the second order cumulant expansion in terms of q – Diffusion Tensor
Imaging (DTI) – provides the standard deviation of the displacement, which relates
to the diffusion coefficient by the Einstein equation. Extending the series expansion
to the fourth order of q – Diffusion Kurtosis Imaging*<sup>1-4</sup>* (DKI) – would reveal the
kurtosis of the displacement PDF. Both diffusion and kurtosis values have shown
to be useful in the diagnosis of stroke and to investigate white matter pathologies.

# Data acquisition:
Since the apparent diffusion tensor has 6 independent elements and the kurtosis tensor has 15 elements, there is a total of 21 parameters to be estimated*<sup>1,2</sup>*. As an additional degree of freedom is associated with the noise free nondiffusion-weighted signal at least 22 diffusion-weighted images must be acquired for DKI. It can be further shown that there must be at least three distinct b-values, which only differ in the gradient magnitude. Furthermore, at least 15 distinct diffusion (gradient) directions are required*<sup>1</sup>*. Some additional consideration must be made.  The maximal b-value should be chosen carefully and is a trade-off between accuracy and precision. While for DTI, diffusion-weighted images are typically acquired with rather low b-values, about 1000 *s⁄mm<sup>2</sup>* , somewhat stronger diffusion sensitizing gradients need to be applied for DKI as the quadratic term in the b-value needs to be apparent. It is shown that b-values of about 2000 *s⁄mm<sup>2</sup>*  are sufficient to measure the degree of non-Gaussianity with an acceptable precision *<sup>3</sup>*. 

A wide range of DKI data acquisition protocols in line with these considerations are possible and
reported in recent literature. Depending on the set of diffusion parameters one is interested in, a specific acquisition protocol can be computed, i.e. b-values and gradient directions, that is optimal in terms of highest achievable precision on the measurements of interest*<sup>5</sup>* (mail jelle.veraart@nyumc.org for more information).

# Data processing
Diffusion-weighted images are corrupted by noise, Gibbs ringing, EPI distortions, eddy current distortions, motion, and other physiological artifacts. The correction of those artifacts to improve the visual and statistical inspection of the diffusion data gets lots of attention by many research around the world. The everlasting development of tools and software packages reflects the importance of good quality diffusion weighted data for accurate, precise, and robust DTI and DKI analyses. At this moment, we don't provide a full pre-processing pipeline (work in progress), however, we recommend to process your diffusion-weighted as follows prior to applying _dki_fit.m_:

1. **Denoising<sup>6</sup>** (www.mrtrix.org, function _dwidenoise_)
2. **Gibbs correction<sup>7</sup>** (https://bitbucket.org/reisert/unring)  
3. **EPI distortion correction** (www.fmrib.ox.ac.uk/fsl, function _topup_)
4. **Eddy current distortion and motion correction** (www.fmrib.ox.ac.uk/fsl, function _eddy_)
5. **Outliers detection<sup>8</sup>** (http://visielab.uantwerpen.be/irlls)

A streamlined version of this pipeline will be provided as soon as possible. Obviously, users are free to skip, change, or add steps to this pipeline as they please.  Don't hesitate to contact jelle.veraart@nyumc.org if you have questions or comments regarding the pre-processing.
    
# Tensor estimation
The DTI and DKI model have in common that they can be
structured into a linear regression form depending on the natural logarithm of the
diffusion-weighted MR signals. The (weighted) linear least squares estimator has a
closed-form solution and a low computation cost. Moreover, the linear estimators
are very accurate, especially compared to the nonlinear alternative if the SNR of all
(Rician distributed) data exceeds two<sup>9</sup>. If that condition is not met, more advanced
estimators need to be considered<sup>10</sup> (mail jelle.veraart@nyumc.org for more information).

As diffusion of water molecules is a physical property of the tissue
being measured, diffusional tensor estimates must be physically and biologically
meaningful. Unfortunately, in many cases, diffusion and kurtosis values might lie
outside a physically acceptable range due to the presence of noise, imaging artifacts
such as Gibbs ringing, or misalignment of the diffusion-weighted images. Hence, following constraints are often imposed during tensor fitting<sup>11</sup>:

**1. Positive apparent diffusion coefficient:**
To reconcile with the physical phenomenon of molecular diffusion, Dapp should be
positive along each possible gradient direction. Alternatively, one can state that the
diffusion tensor D should be positive definite.

**2. Positive apparent kurtosis coefficient**
Theoretically, kurtosis might be negative if diffusion is fully restricted. However, fully restricted diffusion is not expected in biological tissue. Therefore, it is generally assumed that the apparent kurtosis coefficient should be positive.

**3. Upper bound on apparent kurtosis coefficient**
Assuming that the log-transformed diffusion-weighted signal along a fixed gradient
direction is a monotonically decreasing function of the b-value, then the apparent kurtosis coefficient cannot exceed 3/(bD), with D being the apparent diffusion coefficient.

Minimizing the linear least squares object function subject to linear equality and
inequality constraints can be done with quadratic programming
(QP). A solution is given by the active set method. Initially,
the unconstrained closed-form solution is computed and checked on its feasibility.
An estimate is called feasible if none of the constraints is violated. If so, this
unconstrained estimate is the solution, i.e. the global optimum, of the constrained
optimization problem. However, if at least one constraint is violated, a feasible
initial guess will be computed using linear programming methods to initiate an
iterative process. So, basically, the active set method is an iterative method that
solves a sequence of equality-constrained quadratic subproblems during which the
set of active constraints are iteratively updated. The final solution always satisfies
all constraints.


# Parameter calculation
Since the diffusion tensor is a subset of the diffusion kurtosis model parameters, all DTI parameters  can again be computed. It is noteworthy that, on the one hand, DKI provides a more objective and accurate quantification of these scalar metrics in that the b-value dependence of the estimated diffusivity is eliminated or at least strongly reduced <sup>12</sup>. On the other hand, DKI provides additional rotationally invariant metrics of diffusional non- Gaussianity, complementary to the diffusion metric obtained with DTI. The most commonly used kurtosis metrics are: mean kurtosis, radial kurtosis, and axial kurtosis.

# Pitfalls
## Interpretation
The potential risk of DKI and DTI is the over-interpretation of observed changes
in diffusional measures. Both models just arise from a mathematical expansion
of the diffusion-weighted signal as a function of the b-value and, as such, do not
involve any biophysical modeling. From a change in kurtosis or diffusivity, one might only
conclude that there is something in the tissue microstructure that is changing
the way that molecules can diffuse. More specific inferences, however, are not
substantiated without the justification of a biophysical model that helps to interpret
the biophysical meaning of DTI/DKI metric changes. 

## Outliers or "black voxels"
The Kurtosis model is an ill-conditioned problem. Kurtosis is undefined when diffusivity is zero, and kurtosis parameters (and therefore downstream model parameters) are sensitive to small fluctuations in diffusivity due to noise or artifacts. This is demonstrated by the equations and figure below, where the presence of Gibbs artifacts in the diffusion weighted signal propagates into the notorious black voxels that are sometimes present in kurtosis maps.

We recommend the use of a processing pipeline that addresses potential sources of undesirable signal fluctuations, such as Designer, described above.

![](https://github.com/NYU-DiffusionMRI/WMTI/blob/master/pitfalls.png)
#White matter tract integrity metrics

Recently, the two-tensor model has been studied to elucidate the underpinnings of DKI contrast. In that model, coined _white matter tract integrity<sup>13</sup> (WMTI)_, it is assumed that brain white matter consists of two non-exchanging compartments: an intra-axonal space (ias), consisting of parallel impermeable cylindrical axons and an extra-axonal space (eas). The diffusion in both compartments is assumed to be anisotropic and Gaussian. The white matter model links the DKI metrics to microstructural properties such as the axonal water fraction and the tortuosity of the extra-axonal space.

Please consider following underlying assumptions when interpreting the WMTI metrics:
1.  Axons are assumed to be perfectly aligned. Hence, analysis should be limited to highly coherent fiber bundles.
2.  Intra-axonal diffusivity along the fiber is assumed to be smaller than extra-axonal diffusivity along the fiber. Recent developments in microstructural modeling of the white matter indicate that the opposite might be true. Therefore we now allow users to compute that _second_ option or "branch" ([awf, eas, ias] = wmti_parameters(dt, mask, 2)) to complete their analysis.

# Usage
Currently, we only provide Matlab code, without support for reading or writing Dicom, NifTi, or other commonly used data formats. We ask the user to read their data in matlab using customized tools (e.g. http://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image for NifTi) and work with matlab variables onwards. The variables that needs to be created are: diffusion weighted data matrix _dwi_ [x, y, z, ndwis], diffusion-weighted gradient encoding scheme _b_ [ndwis, 4], and, optionally, a brainmask covering the region-of-interest.

Commands:

* [b0, dt] = dki_fit(dwi, grad, mask, constraints)
* [fa, md, rd, ad, fe, mk,  rk, ak] = dki_parameters(dt, mask)
* [awf, eas, ias] = wmti_parameters(dt, mask, branch)

The resulting parameter maps can be saved in preferred image format afterwards. More details on input and output variables is provided in the respective help files. 


## References 
1. J.H. Jensen, J.A. Helpern, A. Ramani, H. Lu, K. Kaczynski. Diffusional kurtosis imaging: the quantification of non-Gaussian water diffusion by means of MRI. Magn Reson Med 2005;53:1432-1440.
2. H. Lu, J.H. Jensen, A. Ramani, J.A. Helpern. Three-dimensional characterization of non-Gaussian water diffusion in humans using diffusion kurtosis imaging (DKI). NMR Biomed 2006;19:236-247.
3. J.H. Jensen, J.A. Helpern. MRI Quantification of non-Gaussian water diffusion by kurtosis analysis. NMR Biomed 2010; 23:698-710.
4. J. Veraart and J. Sijbers,  (2016) Diffusion Kurtosis Imaging, In W. Van Hecke,   L. Emsell, S. Sunaert (Eds.), Diffusion Tensor Imaging: a practical handbook, (pp. 407-418). New York, NY Springer. 
5. D.H. Poot, A.J. den Dekker, E. Achten, M. Verhoye, J. Sijbers. Optimal experimental design for diffusion kurtosis imaging. IEEE TMI, 29(3):819-29, 2010.
6. J. Veraart, E. Fieremans, and D.S. Novikov. Diffusion MRI noise mapping using random matrix theory. Magnetic Resonance in Medicine, 2016, early view, DOI: 10.1002/mrm.26059
7. J. Veraart, E. Fieremans, I.O. Jelescu, F. Knoll, and D.S. Novikov. Gibbs ringing in diffusion MRI. Magnetic Resonance in Medicine, 76(1) 301-314, 2016.
8. Q. Collier, J. Veraart, B. Jeurissen, A.J. den Dekker, and J. Sijbers.  Iterative reweighted linear least squares for accurate, fast, and robust estimation of diffusion magnetic resonance parameters. Magnetic Resonance in Medicine, 73(6):2174-2184, 2015.
9. J. Veraart, J. Sijbers, S. Sunaert, A. Leemans, and B. Jeurissen. Weighted linear least squares estimation of diffusion MRI parameters: strenghts, limitations and pitfalls. NeuroImage, 81:335-346, 2013. 
10. J. Veraart, J. Rajan, R.R. Peeters, A. Leemans, S. Suneart, and J. Sijber.s Comprehensive framework for accurate diffusion MRI parameter estimation. Magnetic Resonance in Medicine, 70(4):972-84, 2013.
11. A. Tabesh, J.H. Jensen, B.A. Ardekani, J.A. Helpern. Estimation of tensors and tensor-derived measures in diffusional kurtosis imaging. Magn Reson Med 2011; 65:823-836.
12. J. Veraart, D.H. Poot, W. Van Hecke, I. Blockx, A. Van der Linden, M. Verhoye, and J. Sijbers. More accurate estimation of diffusion tensor parameters using diffusion kurtosis imaging. Magnetic Resonance in Medicine, 65(1):138-145, 2011.
13. E Fieremans, J.H. Jensen, and J.A. Helpern. White matter characterization with diffusional kurtosis imaging, Neuroimage 58.1 (2011): 177-188.


