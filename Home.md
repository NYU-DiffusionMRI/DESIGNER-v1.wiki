# Diffusion Kurtosis Imaging:
The sensitization of a MR image to the molecular diffusion is called diffusion-weighted MRI (or
diffusion MRI, dMRI). Statistically spoken, the signal intensity of each voxel in a
diffusion MR image depends on the displacement probability distribution function
(PDF) of water molecules captured in the imaged volume. The knowledge of that
displacement PDF would provide information about the geometry of the underlying
tissue microstructure, at scales much smaller than the imaging resolution. For
example, in fibrous tissue, water molecules tend to diffuse more along the fibers,
enabling researchers to obtain information about the orientation and integrity of the
underlying tissue. Unfortunately, due to hardware limitations and time constraints,
the full displacement PDF can generally not be computed. However, the cumulant
expansion of the diffusion-weighted signal allows extracting several statistics from
that PDF. Indeed, the second order cumulant expansion in terms of q – Diffusion Tensor
Imaging (DTI) – provides the standard deviation of the displacement, which relates
to the diffusion coefficient by the Einstein equation. Extending the series expansion
to the fourth order of q – Diffusion Kurtosis Imaging (DKI) – would reveal the
kurtosis of the displacement PDF. Both diffusion and kurtosis values have shown
to be useful in the diagnosis of stroke and to investigate white matter pathologies.

# Data acquisition:

Since the apparent diffusion tensor has 6 independent elements and the kurtosis tensor has 15 elements, there is a total of 21 parameters to be estimated. As an additional degree of freedom is associated with the noise free nondiffusion-weighted signal at least 22 diffusion-weighted images must be acquired for DKI. It can be further shown that there must be at least three distinct b-values, which only differ in the gradient magnitude. Furthermore, at least 15 distinct diffusion (gradient) directions are required (Jensen et al. 2005). Some additional consideration must be made.  The maximal b-value should be chosen carefully and is a trade-off between accuracy and precision. While for DTI, diffusion-weighted images are typically acquired with rather low b-values, about 1000 s⁄mm^2 , somewhat stronger diffusion sensitizing gradients need to be applied for DKI as the quadratic term in the b-value needs to be apparent. It is shown that b-values of about 2000 s⁄mm^2  are sufficient to measure the degree of non-Gaussianity with an acceptable precision (Jensen & Helpern 2010). 

# Data processing

# Tensor estimation

# Parameter calculation
Since the diffusion tensor is a subset of the diffusion kurtosis model parameters, all DTI parameters  can again be computed. It is noteworthy that, on the one hand, DKI provides a more objective and accurate quantification of these scalar metrics in that the b-value dependence of the estimated diffusivity is eliminated or at least strongly reduced [Veraart et al., 2011a]. On the other hand, DKI provides additional rotationally invariant metrics of diffusional non- Gaussianity, complementary to the diffusion metric obtained with DTI. The most commonly used kurtosis metrics are:

# Pitfalls
## Interpretation
The potential risk of DKI and DTI is the over-interpretation of observed changes
in diffusional measures. Both models just arise from a mathematical expansion
of the diffusion-weighted signal as a function of the b-value and, as such, do not
involve any biophysical modeling [Fieremans et al., 2011, De Santis et al., 2012,
Nilsson et al., 2013]. From a change in kurtosis or diffusivity, one might only
conclude that there is something in the tissue microstructure that is changing
the way that molecules can diffuse. More specific inferences, however, are not
substantiated without the justification of a biophysical model that helps to interpret
the biophysical meaning of DTI/DKI metric changes. Recently, the two-tensor
model has been studied to elucidate the underpinnings of DKI contrast [Fieremans
et al., 2011]. In that model, it is assumed that brain white matter consists of
two non-exchanging compartments: an intra-axonal space, consisting of parallel impermeable cylindrical axons and an extra-axonal space. The diffusion in both
compartments is assumed to be anisotropic and Gaussian. The white matter
model links the DKI metrics to microstructural properties such as the axonal water
fraction and the tortuosity of the extra-axonal space.

## Outliers or "black voxels"

#White matter tract integrity metrics

# Usage

## References 