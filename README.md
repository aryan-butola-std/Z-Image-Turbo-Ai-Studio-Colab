Z-Image Turbo AI Studio
A browser-based text-to-image interface that runs inside Google
Colab using a Colab GPU runtime.

The project uses the exact model:

EnzinoGenie/z-image-turbo-8bit

It provides a simple web interface for generating images, browsing and
downloading saved results, monitoring runtime resources, and adjusting
generation settings.
Features
- Text to Image --- generate images from text prompts.
- Gallery --- view, download, and delete generated images.
- System Monitor --- inspect runtime and GPU resource information.
- Memory Manager --- access the available memory-cleanup controls.
- Settings --- adjust supported image sizes, inference steps, and
  guidance.
- Generation protection --- a lock helps prevent overlapping
  generation requests.
- GPU-conscious inference --- includes GPU memory checks and
  memory-saving options such as VAE tiling and slicing where
  supported.
- Colab interface --- serves the Flask website from the notebook
  and displays it in the notebook output.
Requirements
- A Google account with access to Google Colab.
- A Colab runtime with a compatible GPU. The notebook is configured
  for an NVIDIA T4.
- Internet access from the Colab runtime to install dependencies and
  download the model.
- A modern web browser.
Important: This project runs on the GPU assigned to your Colab
session. It does not make image generation independent of GPU hardware.
GPU availability, memory limits, session duration, and usage
restrictions are controlled by Google Colab.
Getting Started
1. Download or open the project notebook:
   Z-Image-Turbo-AI-Studio-CLEAN.ipynb.
2. Upload it to Google Colab, or open it from your Google Drive.
3. In Colab, select Runtime → Change runtime type.
4. Choose a GPU runtime. Select T4 GPU if it is available.
5. For a clean start, select Runtime → Disconnect and delete
   runtime (if needed), reconnect with the GPU runtime, and then run
   the notebook cells from top to bottom.
6. Allow the dependency-installation and model-loading cells to finish.
7. Run the cell that starts the Flask server and displays the website.
8. Use the embedded website in the notebook output.
The first startup can take time because dependencies and model files may
need to be downloaded.
Using the Website
Text to Image
1. Open the Text to Image tab.
2. Enter a descriptive prompt.
3. Choose the available generation settings.
4. Start generation and wait for the result.
5. Find saved outputs in the Gallery.
The notebook's initial settings are:

  Setting                           Default
  Width                                 560
Height                                560
Steps                                  12
Guidance                              0.0
Minimum free GPU memory check        2 GB

The interface supports the configured width and height choices of 512,
560, 640, and 768 pixels, and step choices of 9, 12, 15, 20, and 25.
Guidance can be adjusted from 0 to 10.

Actual generation time and the settings that can run successfully depend
on the available GPU memory and the runtime environment.
Gallery
Generated images are stored in:

/content/ai_gallery

Use the Gallery to view saved images and access the available download
and delete actions. Files are stored in the active Colab runtime and may
be lost when that runtime is deleted or reset. Download images you want
to keep.
System Monitor and Memory Manager
Use the System Monitor to inspect available runtime information.
Memory-management actions can help release resources, but they cannot
increase the physical GPU memory provided by Colab.
Settings
Use the Settings tab to change the generation options exposed by the
interface. Only the values offered by the interface are supported.
Technical Overview
- Model: EnzinoGenie/z-image-turbo-8bit
- Runtime: Google Colab
- GPU target: NVIDIA T4
- Inference framework: PyTorch and Diffusers
- Web server: Flask
- Default web port: 7860
- Gallery directory: /content/ai_gallery
The notebook installs the required Python packages, checks for CUDA
availability, loads the image-generation pipeline, configures
memory-related options, and starts the Flask application.
Troubleshooting
No GPU or CUDA is available
- Confirm that the Colab runtime is set to a GPU.
- Check Runtime → Change runtime type.
- Reconnect to the runtime and run the notebook from the beginning.
Not enough GPU memory
- Close other GPU workloads in the same runtime.
- Use a smaller supported image size or fewer inference steps.
- Restart the runtime if memory is fragmented or a previous operation
  failed.
- Remember that memory-saving options do not remove the GPU's hardware
  limits.
The website does not open
- Confirm that the server-start cell completed without an error.
- Confirm that the notebook displays the embedded website output.
- If the port is already in use or the server appears stale, restart
  the Colab runtime and run all cells from top to bottom.
An image does not appear in the Gallery or cannot be downloaded
- Confirm that generation completed successfully.
- Check that the image is present in /content/ai_gallery.
- Refresh the Gallery after generation.
- If the server has been restarted or notebook cells were run out of
  order, restart the runtime and run all cells from the beginning.
Model download or loading fails
- Check the Colab runtime's internet connection.
- Review the full error output from the model-loading cell.
- Retry in a fresh runtime if the previous initialization was
  interrupted.
Important Notes
- This project is designed to run in Google Colab, not as a standalone
  hosted website.
- The Flask server is intended for use through the Colab notebook's
  embedded output.
- Colab sessions can disconnect, time out, or be reclaimed.
- Files saved only in the Colab runtime are temporary. Save important
  images elsewhere.
- The notebook has been checked for code syntax, but successful model
  loading, image generation, and browser downloads must be verified in
  the actual Colab runtime.
- Model availability, licensing, and usage terms are governed by the
  model publisher. Review the model page before using it.
Model
EnzinoGenie/z-image-turbo-8bit on Hugging
Face
License
No project-specific license is declared in this README. Add a LICENSE
file before distributing the project if you want to specify permissions
and conditions for reuse. The model may have separate terms; check its
model page.
Contributions and Bug Reports
When reporting an issue, include:
- The Colab runtime type and GPU shown in the notebook.
- The cell that failed.
- The complete error traceback.
- The generation settings used, if the issue occurred during
  generation.
Do not include passwords, access tokens, or other private credentials in
bug reports.
