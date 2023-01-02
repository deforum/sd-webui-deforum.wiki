This page contains info on running and special features of the [latest Deforum (v0.7) notebook](https://colab.research.google.com/github/deforum-art/deforum-stable-diffusion/blob/main/Deforum_Stable_Diffusion.ipynb).

## Before you start
**\*\* If you're \*NOT\* intrested in running deforum \*locally\* on your computer, please jump straight to [Running in the cloud - Google Colab](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Deforum-v0.7-Notebook#running-in-the-cloud---google-colab-recommended) \*\*** <br>

Before you start installing and using Deforum Stable Diffusion, there are a few things you need to do:

1. Install [ffmpeg](https://ffmpeg.org/download.html). FFmpeg is a free software project that produces libraries and programs for handling multimedia data. You will need it to process audio and video files. Follow the instructions on the website to download and install FFmpeg on your system (https://trac.ffmpeg.org/wiki/CompilationGuide). Once it is installed, make sure it is in your PATH by running `ffmpeg -h` in your terminal. If you don't get an error message, you're good to go.
2. Install the latest NVIDIA drivers for CUDA 11.7 (may not be necessary for Windows users). NVIDIA CUDA is a parallel computing platform and programming model that enables developers to use the power of NVIDIA graphics processing units (GPUs) to speed up compute-intensive tasks. You will need to install the latest NVIDIA drivers to use Deforum Stable Diffusion. You can find the drivers [here](https://developer.nvidia.com/cuda-toolkit-archive). Follow the instructions on the website to download and install the drivers.
3. Create a [huggingface token](https://huggingface.co/settings/tokens). Hugging Face is a natural language processing platform that provides access to state-of-the-art models and tools. You will need to create a token in order to use some of the automatic model download features in Deforum Stable Diffusion. Follow the instructions on the Hugging Face website to create a token.
4. Install [Anaconda](https://www.anaconda.com/). Anaconda is a free and open-source distribution of Python and R. It includes a package manager called conda that makes it easy to install and manage Python environments and packages. Follow the instructions on the Anaconda website to download and install Anaconda on your system.
5. Install Git for your system. Git is a version control system that helps you track changes to your code and collaborate with other developers. You can install Git with Anaconda by running `conda install -c anaconda git -y` in your terminal. If you have trouble installing Git via Anaconda, you can use the following links instead:
   - [Git for Windows](https://git-scm.com/download/win)
   - [Git for Linux](https://git-scm.com/download/linux)

Once you have completed these steps, you will be ready to install Deforum Stable Diffusion.

## Getting started
To install Deforum Stable Diffusion, follow these steps:

1. Clone the [deforum-stable-diffusion](https://github.com/deforum-art/deforum-stable-diffusion.git) repository and navigate to it:

```
git clone https://github.com/deforum-art/deforum-stable-diffusion.git
cd deforum-stable-diffusion
```

2. Create a suitable anaconda environment for Deforum, activate it, and install Pytorch:

```
conda create -n dsd python=3.10 -y
conda activate dsd
conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia -y
```

3. Install required packages with the install script:

```
python install_requirements.py
```

4. Check your installation by running the Python script:

```
python Deforum_Stable_Diffusion.py
```
## Running the notebook
There are five ways to run Deforum Stable Diffusion notebook: locally with the `.py` file, locally with Jupyter, locally through Colab local-runtime, on Google colab servers, or using any of the available cloud-GPU services like runpod.ai or vast.ai. More info on 3rd party cloud based GPUs coming in the future. 
### Running locally using colab local-runtime (RECOMMENDED)
First, open the [latest Deforum (v0.7) notebook](https://colab.research.google.com/github/deforum-art/deforum-stable-diffusion/blob/main/Deforum_Stable_Diffusion.ipynb) using your prefered google account, then press the 
![image](https://user-images.githubusercontent.com/121192995/210266171-5100da40-ffdf-4103-a9b9-a6d2b74e5984.png) button. This will create a copy of the notebook in your GDrive. Bookmark the link to your own copy of the notebook, because you will need it :). <br>
Now open your anaconda prompt (windows) or terminal (linux) and enter:
```
conda activate dsd
jupyter serverextension enable --py jupyter_http_over_ws
jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' --port=8888 --NotebookApp.port_retries=0
```
The first command will activate your dsd environment; the second one is only needed to be run a single time to enable connections to jupyter or colab, and the last one actually launches the jupyter back-end and gives you a URL which you will need to copy-paste into your colab browser windows as follows: <br>
In your local copy of the deforum notebook browser tab click the arrow next to the connect button, then choose ```Connect to a local runtime:``` <br><br>
![image](https://user-images.githubusercontent.com/121192995/210267057-06d513e1-4e2d-461d-8850-f6845bc8fc99.png) <br><br>
Paste the second URL you got from the latest command (the one that starts with localhost) to the URL field and press connect: <br><br>
![image](https://user-images.githubusercontent.com/121192995/210267309-e843a676-894f-4846-85b1-377c1e223739.png) <br><br>
If it succseefully connected you will see a 'connected' status with a green circle. <br>
Now make sure to remove the ```/``` from the ```models_path``` and ```output_path``` in the Model and Output Paths code cells and uncheck mount_google_drive: <br>
![image](https://user-images.githubusercontent.com/121192995/210267491-bb69c1b5-c49f-4578-ba22-88ef25c5e151.png) <br>
At that point you can just continue and run all the cells one by one, until you get your magical deforum animation output 💯 

### Running locally using Jupyter
### Running locally using the .py script
To run Deforum Stable Diffusion locally, make sure the `dsd` conda environment is active:

```
conda activate dsd
```

Then navigate to the `stable-diffusion` folder and run either the `Deforum_Stable_Diffusion.py` or the `Deforum_Stable_Diffusion.ipynb` file. Running the `.py` file is the quickest and easiest way to check that your installation is working, however, it is not the best environment for tinkering with prompts and settings.

```
python Deforum_Stable_Diffusion.py
```
## Resetting the environment/ starting over
If you need to start over from scratch, you can delete the `stable-diffusion` folder and remove the `dsd` conda environment with the following set of commands:

```
conda deactivate
conda env remove -n dsd
```

With the `dsd` environment removed, you can start over with a fresh installation.
## Running in the cloud - Google Colab (RECOMMENDED)
Just open the [latest Deforum (v0.7) notebook](https://colab.research.google.com/github/deforum-art/deforum-stable-diffusion/blob/main/Deforum_Stable_Diffusion.ipynb), press connect in the upper right corner, and enjoy!
## Exclusive features
### Hybrid Video mode for 2D/3D animations
Please use [this guide](https://docs.google.com/document/d/1I9zJfmmJd9l6aEdPa_JZBbciOw-6r2CsWcesGLbCb-8/edit) for now. <br>
* **hybrid_video_generate_inputframes**
* **hybrid_video_use_first_frame_as_init_image**
* **hybrid_video_motion**
* **hybrid_video_flow_method**
* **hybrid_video_composite**
* **hybrid_video_comp_mask_type**
* **hybrid_video_comp_mask_inverse**
* **hybrid_video_comp_mask_equalize**
* **hybrid_video_comp_mask_auto_contrast**
* **hybrid_video_comp_save_extra_frames**
* **hybrid_video_use_video_as_mse_image**
* **hybrid_video_comp_alpha_schedule**
* **hybrid_video_comp_mask_blend_alpha_schedule**
* **hybrid_video_comp_mask_contrast_schedule**
* **hybrid_video_comp_mask_auto_contrast_cutoff_high_schedule**
* **hybrid_video_comp_mask_auto_contrast_cutoff_low_schedule**



### Exposure/Contrast Conditional Settings
* **mean_scale**
* **var_scale**
* **exposure_scale**
* **exposure_target**

### Color Match Conditional Settings
* **colormatch_scale**
* **colormatch_image**
* **colormatch_n_colors**
* **ignore_sat_weight**

### CLIP\Aesthetics Conditional Settings
* **clip_name**
* **clip_scale**
* **aesthetics_scale**
* **cutn**
* **cut_pow**

### Other Conditional Settings
* **init_mse_scale**
* **init_mse_image**
* **blue_scale**

### Conditional Gradient Settings
* **gradient_wrt**
* **gradient_add_to**
* **ecode_method**
* **grad_threshold_type**
* **clamp_grad_threshold**
* **clamp_start**
* **clamp_stop**
* **grad_inject_timing**



