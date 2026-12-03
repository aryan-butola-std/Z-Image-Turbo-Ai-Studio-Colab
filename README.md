# Z-Image Turbo AI Studio

A browser-based AI image generation studio powered by **Z-Image Turbo 8-bit**, running entirely inside Google Colab.

This project provides a simple web interface for generating AI images, managing generated images, monitoring system resources and managing GPU memory — all from a single Jupyter notebook.

## ✨ Features

- **Text-to-Image Generation** — Generate images from natural-language prompts.
- **Image Gallery** — View, manage and delete generated images.
- **System Monitor** — Monitor CPU, RAM, GPU VRAM and disk usage.
- **Memory Manager** — Safely clean unused Python objects and CUDA cache without unloading the model.
- **Generation Safety** — Check available GPU memory before generation and prevent simultaneous generation requests.
- **Custom Settings** — Adjust image dimensions, inference steps and guidance scale.
- **Embedded Web Interface** — Use the application directly inside Google Colab.

## 🧠 AI Model

This project uses the following model:

**EnzinoGenie/z-image-turbo-8bit**

The model is loaded through Hugging Face Diffusers and runs on a CUDA-enabled GPU.

The model weights are downloaded when the notebook is executed. They are not included in this repository.

## 🖥️ Technology Stack

- Python
- Google Colab
- PyTorch
- Hugging Face Diffusers
- Transformers
- Bitsandbytes
- Flask
- HTML
- CSS
- JavaScript
- Pillow
- psutil

## 🚀 Getting Started

### Step 1: Open the notebook in Google Colab

Download or open `Z-Image-Turbo-AI-Studio-GitHub.ipynb`.

Upload it to Google Colab or open it from your GitHub repository.

### Step 2: Enable GPU

In Google Colab:

1. Open **Runtime**.
2. Select **Change runtime type**.
3. Choose **T4 GPU** or another supported CUDA GPU.
4. Save the changes.

A compatible CUDA-enabled GPU is required.

### Step 3: Run the notebook

Execute all notebook cells in order, from top to bottom.

The notebook will:

1. Check the runtime environment.
2. Install the required Python packages.
3. Download and load the AI model.
4. Apply FP16 stability and memory optimizations.
5. Initialize image generation and gallery functions.
6. Initialize the Flask backend and API routes.
7. Start the web server.
8. Display the application inside Google Colab.

The first execution may take several minutes because the model needs to be downloaded.

### Step 4: Use the application

Once the final cell runs successfully, the website will appear inside the notebook.

## 🎨 Application Sections

### Text to Image
Enter a text prompt and generate an image using the Z-Image Turbo model.

### Gallery
Browse generated images and delete images you no longer need.

### System Monitor
View CPU usage, RAM usage, GPU information, VRAM usage and disk space.

### Memory Manager
Run safe memory cleanup to release unused Python objects and cached GPU memory while keeping the model loaded.

### Settings
Configure supported image dimensions, inference steps and guidance scale.

## ⚙️ Default Configuration

| Setting | Default |
|---|---|
| Model | EnzinoGenie/z-image-turbo-8bit |
| Image width | 560 |
| Image height | 560 |
| Inference steps | 12 |
| Guidance scale | 0.0 |
| Minimum free GPU memory | 2 GB |
| Backend | Flask |
| Server port | 7860 |

Available width and height values are 512, 560, 640 and 768 pixels.

Available inference step values are 9, 12, 15, 20 and 25.

## 📁 Gallery Storage

Generated images are saved inside:

`/content/ai_gallery`

**Important:** Google Colab storage is temporary. Images may be lost when the runtime is deleted, reset or disconnected. Download important images before ending your session.

## ⚠️ Important Notes and Limitations

- This project runs inside an individual Google Colab runtime.
- A compatible GPU is required for image generation.
- Generation speed and available image sizes depend on GPU resources.
- The first run downloads the model.
- The web application remains available only while the Colab runtime and Flask server are running.
- GitHub hosts the notebook, not the live application.
- Each user must run their own copy of the notebook.
- The application does not implement user accounts or authentication.
- Do not expose your active Colab runtime URL as a public production service.
- Colab usage limits and GPU availability are controlled by Google.

## 🔒 Privacy and Security

The notebook does not require you to publish API keys or personal credentials.

Do not commit:
- Hugging Face access tokens
- API keys
- Passwords
- Personal credentials
- Private generated images
- Model weight files unless their distribution is permitted

## 📜 Model and License Information

This project uses the model hosted at:

https://huggingface.co/EnzinoGenie/z-image-turbo-8bit

Please review the model's license and usage conditions before using it, redistributing it or deploying applications based on it.

The license for this notebook's code is separate from the model's license. Any license added to this repository applies only to material you have the right to license.

## 👨‍💻 Project

**Z-Image Turbo AI Studio**

Built as a Google Colab-based AI image generation project with an integrated browser interface.

If you find this project useful, consider giving the repository a ⭐.

---

*This is an experimental Colab-based application, not a permanently hosted production service.*
