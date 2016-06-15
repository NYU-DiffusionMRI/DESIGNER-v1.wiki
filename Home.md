# Diffusion Kurtosis Imaging:

# Data acquisition:

Since the apparent diffusion tensor has 6 independent elements and the kurtosis tensor has 15 elements, there is a total of 21 parameters to be estimated. As an additional degree of freedom is associated with the noise free nondiffusion-weighted signal at least 22 diffusion-weighted images must be acquired for DKI. It can be further shown that there must be at least three distinct b-values, which only differ in the gradient magnitude. Furthermore, at least 15 distinct diffusion (gradient) directions are required (Jensen et al. 2005). Some additional consideration must be made.  The maximal b-value should be chosen carefully and is a trade-off between accuracy and precision. While for DTI, diffusion-weighted images are typically acquired with rather low b-values, about 1000 s⁄mm^2 , somewhat stronger diffusion sensitizing gradients need to be applied for DKI as the quadratic term in the b-value needs to be apparent. It is shown that b-values of about 2000 s⁄mm^2  are sufficient to measure the degree of non-Gaussianity with an acceptable precision (Jensen & Helpern 2010). 

# Data processing

# Tensor estimation

# Parameter calculation
Since the diffusion tensor is a subset of the diffusion kurtosis model parameters, all DTI parameters  can again be computed. It is noteworthy that, on the one hand, DKI provides a more objective and accurate quantification of these scalar metrics in that the b-value dependence of the estimated diffusivity is eliminated or at least strongly reduced [Veraart et al., 2011a]. On the other hand, DKI provides additional rotationally invariant metrics of diffusional non- Gaussianity, complementary to the diffusion metric obtained with DTI. The most commonly used kurtosis metrics are:

# Pitfalls

# Usage
