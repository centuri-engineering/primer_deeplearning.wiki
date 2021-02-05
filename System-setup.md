# Operating system
Most of the information here are using linux-based system (ubuntu) as example, for windows system the principle should be similar but details for installing drivers and system libraries might differ. Those information could be find easily on the internet.

# Hardware
You will usually need a (Nvidia) GPU if you want to do the model training yourself. If not, you can still install tensorflow and run most of the code, but the training process would be extremely long (>10x). 

# Virtual environment
I would recommend using anaconda to create/manage working environments. 
It will handle the installation of GPU libraries (libcudaXXX) for you and set the library path for you when you activate the environment.
Using virtual environment also let you to well separate different package to avoid version conflicts. For example, working on different versions of tensorflow. 

# Docker
Docker container is another good choice to separate working environment. Some DL codes are released with docker images so that specific tensorflow/cuda versions would be taken care by the docker. 