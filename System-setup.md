## Operating system
Most of the information here are using Linux-based system (ubuntu) as example, for Windows system the principle should be similar but details for installing drivers and system libraries might differ. Those information could be find easily on the internet.

## Hardware
You will usually need a (Nvidia) GPU if you want to do the model training yourself. If not, you can still install tensorflow and run most of the code, but the training process would be extremely long (>10x). 

## Virtual environment
I recommend using anaconda to create/manage working environments. 
It will handle the installation of GPU libraries (libcudaXXX) and set the library path when you activate the environment.
Using virtual environment also let you to separate different packages to avoid version conflicts. For example, you might need different versions of tensorflow when you working/testing on different projects. 
See [here](https://docs.anaconda.com/anaconda/user-guide/tasks/tensorflow/) for more details.

## Docker
Docker container is another good choice to separate working environment. Some DL codes are released with docker images so that specific tensorflow/cuda versions would be taken care by the docker. 
See [here](https://www.tensorflow.org/install/docker) and [here](https://github.com/NVIDIA/nvidia-docker) for more details.

## Tensorflow
There are many mature deep learning libraries available right now, tensorflow, pytorch (fastai), mxnet..etc. I have started with fastai and tried mxnet then finally stick to tensorflow due to the tensorboard visualization support and its widely available tutorials. One big inconvenience of using tensorflow is that its api changes rapidly and there is a major revision from TF1 to TF2. There are many legacy codes written in TF1 which cannot be run on TF2 without significant rewriting. Even under TF1, different versions would have incompatible importing path or api calls. 

One strategy I used for implementation and development was to create a conda environment with exactly the same TF version as the original code I want to implement. Use this environment to understand the code logic and test the code. Afterward, I would develop in the TF version I currently use.

## Some notes on tensorflow-gpu installation
As you want to access the GPU computing power, in addition to the tensorflow package, you will also need the CUDA library and Nvidia graphic card driver. It is where most of the installation problems came from. In the simplest scenario, your computer would already have the Nvidia graphic card driver installed as you use it to power the display capability of your computer. 

Sometimes the installed version would be too old to be compatible with newer CUDA library and tensorflow version, then you will need to update it. In linux, the default graphic driver could be Nouveau open source driver. In this case, you have to install the Nvidia driver. ([Ref](https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-18-04-bionic-beaver-linux))

Once you have the GPU driver installed, you shall be able to check the GPU status and driver version by running `nvidia-smi` command. Next step is to install the CUDA library corresponding to your tensorflow version. Fortunately, conda can handle this for you if you install tensorflow by `conda install tensorflow-gpu`. Under the hood, conda installs the CUDA libraries within your conda environment path. If for any reason (e.g. specific version of TF not available on the anaconda cloud) you want to install tensorflow from pypi using `pip install tensorflow`, you will need to install the corresponding CUDA library by yourself. 

Also note that the tensorflow package on pypi contains both CPU/GPU veersion since TF2.X. On the contrary if you install it via conda, you still need to specify _tensorflow-gpu_ so that CUDA library will be installed together.

For installation of CUDA libraries (cuda toolkit and cudnn), here are some useful links: [official_cudatoolkit](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html), [official_cudnn](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html)

![tf installation flowchart](https://raw.githubusercontent.com/centuri-engineering/primer_deeplearning/main/res/tf_install_flow.png)

