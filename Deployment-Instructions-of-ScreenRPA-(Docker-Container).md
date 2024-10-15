## Before run

For development in Windows, make sure you have [Docker](https://docs.docker.com/desktop/install/windows-install/) installed and working. You also need to have [Windows Subsystem for Linux (WSL) enabled](https://www.tenforums.com/tutorials/46769-enable-disable-windows-subsystem-linux-wsl-windows-10-a.html) if you do not have it by default.  On Linux this is optional, since all Python packages on this project are compatible with it.

Remind: If you are going to run this on your local machine (not a container), you need to have [Python](https://www.python.org/downloads/) and [PostgreSQL](https://www.postgresql.org/download/) installed.

If desired, you can create an isolated installation of the project requirements by creating a [virtual environment](https://docs.python.org/3/library/venv.html#:~:text=A%20virtual%20environment%20is%20a,part%20of%20your%20operating%20system.).

## Create Docker container

If you have a Nvidia GPU, we recommend you to run **`docker-compose -f docker/docker-compose-nvidia.yml up`** for the sake of efficiency with test models and installed dependencies. For this, it is necessary to install the [CUDA Toolkit 12.2' from the official Nvidia Developer website](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exe_local) (You can check your CUDA version pasting this command `nvcc --version` in your terminal). For more information about this, we recommend visiting [page "CUDA (NVIDIA) Installation"](https://github.com/RPA-US/screenrpa/wiki/CUDA-(NVIDIA)-Installation) of this wiki for more information.

However, if you do not have an Nvidia GPU, try to open a terminal emulator, navigate to the root directory of the project and run **`docker-compose -f docker/docker-compose.yml up`** to create the container. 

This container will be composed of two images:
- screenrpa-screenrpa: Image with the project code and dependencies, mounted in /screenrpa
- db: PostgreSQL image to store the database. Attention: Port 5432 must be open.


## Run the ScreenRPA APP

Continue with the next step [Project initialization](https://github.com/RPA-US/screenrpa/wiki/Project-Initialization) to run the ScreenRPA App.