# Grayscale Image Generation: VAE + U-Net

A small latent-diffusion-style model for grayscale images, inspired by Stable Diffusion and built from scratch in PyTorch.

- **Autoencoder (VAE)** with skip connections and CBAM attention compresses images into a latent space.
- **Custom U-Net** with timestep embeddings handles the denoising step for image-to-image generation.

Notebook: [autoencoder_vae_skip_grayscale.ipynb](autoencoder_vae_skip_grayscale.ipynb)

## Run

Open the notebook in Google Colab with a GPU. It downloads its dataset from Kaggle, so upload your `kaggle.json` API token when asked.
