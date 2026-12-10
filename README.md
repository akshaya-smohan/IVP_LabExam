# IVP_LabExam

# SET 8 - Q1. Image Dehazing Using Dark Channel Prior

## 1. Aim

To implement image dehazing using the Dark Channel Prior (DCP) technique and improve the transmission map using a Guided Filter. The performance is evaluated by comparing the dehazed images with and without refinement using PSNR and SSIM metrics.

## 2. Introduction

Image dehazing is the process of removing haze or fog from images to improve visibility and image quality. Haze reduces image contrast and makes objects appear unclear.

The Dark Channel Prior (DCP) is an image dehazing technique based on the observation that most local patches in outdoor haze-free images contain some pixels with very low intensity in at least one RGB channel.

The experiment uses an outdoor image from the O-HAZE dataset.

## 3. Methodology

The implementation consists of the following steps:

**1. Dark Channel Calculation**

The minimum intensity among the RGB channels is calculated within a local neighbourhood.

\[
D(x)=\min_{y\in\Omega(x)}\min_c I^c(y)
\]

The patch size is calculated using:

\[
7+2(k\bmod 5)
\]

For this experiment, the selected patch size is **11**.

**2. Atmospheric Light Estimation**

The brightest pixels in the dark channel are identified. The corresponding brightest pixel in the original image is selected to estimate atmospheric light.

Estimated atmospheric light:

\[
A=[0.6941,\ 0.7216,\ 0.7961]
\]

**3. Transmission Map Estimation**

The transmission map estimates the amount of light reaching the camera without scattering.

\[
t(x)=1-\omega\min_c\left(\frac{I^c(x)}{A^c}\right)
\]

Here, \(\omega=0.95\).

**4. Guided Filter Refinement**

The estimated transmission map may contain noise and unwanted edges. A Guided Filter is implemented from scratch using box filtering, mean, variance and covariance calculations. It smooths the transmission map while preserving important image boundaries.

**5. Image Recovery**

The haze-free image is recovered using:

\[
J(x)=\frac{I(x)-A}{\max(t(x),t_0)}+A
\]

Here, \(t_0=0.1\).

Two outputs are generated: one without guided filtering and another with guided filtering.

## 4. Experimental Results

The O-HAZE outdoor image was used as input. The following results were obtained:

- Original Hazy Image: The input image contains visible haze and reduced clarity.
- Dark Channel: Represents minimum intensity values in local image regions.
- Original Transmission: Shows the estimated transmission values.
- Refined Transmission: Shows a smoother transmission map after guided filtering.
- Dehazed Without Refinement: Haze is reduced, but some noise and artifacts remain.
- Dehazed With Guided Filter: Produces a smoother result with better edge preservation.

### Performance Evaluation

PSNR and SSIM are used to evaluate the quality of the recovered images against the ground-truth image.

| Evaluation Metric | Without Refinement | With Guided Filter |
|---|---:|---:|
| PSNR (dB) | 15.1880 | 15.5514 |
| SSIM | 0.5642 | 0.6074 |

**Observation:**

After applying Guided Filtering, PSNR increased from 15.1880 dB to 15.5514 dB, while SSIM increased from 0.5642 to 0.6074.

This indicates that guided filtering improved the reconstruction quality and structural similarity of the dehazed image.

## 5. Limitations of Dark Channel Prior

**Failure in Sky Regions:**

Sky regions are naturally bright and have high intensity in all RGB channels. Therefore, they do not satisfy the dark channel assumption. This can result in incorrect transmission estimation and unnatural sky colours.

**Failure on White Objects:**

White objects such as white buildings, vehicles and walls have high intensity in all colour channels. The dark channel assumption becomes invalid, which may lead to incorrect haze estimation and colour distortion.

## 6. Conclusion

The Dark Channel Prior technique was successfully implemented to remove haze from an outdoor image. Atmospheric light and transmission maps were estimated, and a Guided Filter was implemented from scratch to refine the transmission map.

The experimental results show that guided filtering improved PSNR from 15.1880 to 15.5514 dB and SSIM from 0.5642 to 0.6074. Therefore, transmission refinement improved the overall dehazing result. However, the DCP method has limitations in bright sky regions and on white objects because these regions violate the dark channel assumption.
