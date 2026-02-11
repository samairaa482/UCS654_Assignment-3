# UCS654_Assignment-3


## Dataset
- **Feature used:** NO₂ concentration
- **Dataset:** India Air Quality Data (Kaggle)
- **Link:** https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data

  ## Objective
To learn an **unknown probability density function** of a transformed random variable using a **Generative Adversarial Network (GAN)**.

# Step 1: Variable Transformation

Given the original variable `x` (NO₂ concentration), we apply the transformation:

z = x + a_r * sin(b_r * x)

Where:
- a_r = 0.5 × (r mod 7)
- b_r = 0.3 × (r mod 5 + 1)


These parameters introduce a **nonlinear distortion**, making analytical PDF estimation difficult.

## Step 2: PDF Estimation using GAN

### Key Assumptions
- The transformed variable `z` is sampled from an **unknown distribution**
- No parametric form (Gaussian, exponential, etc.) is assumed
- The GAN learns the distribution **implicitly** from samples

### GAN Setup
- **Generator**
  - Input: Noise ε ~ N(0,1)
  - Output: Fake sample z_f
- **Discriminator**
  - Input: Sample (real z or fake z_f)
  - Output: Probability of being real

### Loss Function
- Binary Cross Entropy (BCE)

### Optimizer
- Adam Optimizer

## Step 3: PDF Approximation

After training:
1. Generate a large number of samples from the generator
2. Estimate the PDF using:
   - Histogram Density Estimation
   - Kernel Density Estimation (KDE)

This gives an empirical approximation p̂(z).

## Observations

### Mode Coverage
- GAN captures the multi-modal nature of the transformed distribution
- No significant mode collapse observed

### Training Stability
- Generator and discriminator losses oscillate smoothly
- Indicates stable adversarial training

### Quality of Generated Distribution
- KDE of GAN-generated samples closely matches empirical histogram
- Smooth PDF without assuming any analytical form

