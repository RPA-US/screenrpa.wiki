## Before run

You have two options to deploy ScreenRPA using Docker:

* (Recommended) Download the [Docker image from the Docker Hub](https://hub.docker.com/r/amartinezrojas/screenrpa) executing `docker push amartinezrojas/screenrpa:v1` in your terminal.
* Create a Docker container using the Dockerfile and docker-compose.yml placed in this project and follow the instructions provided further down on this same wiki page.

For development in Windows, make sure you have [Docker](https://docs.docker.com/desktop/install/windows-install/) installed and working. You also need to have [Windows Subsystem for Linux (WSL) enabled](https://www.tenforums.com/tutorials/46769-enable-disable-windows-subsystem-linux-wsl-windows-10-a.html) if you do not have it by default.  On Linux this is optional, since all Python packages on this project are compatible with it.

Remind: If you are going to run this on your local machine (not a container), you need to have [Python](https://www.python.org/downloads/) and [PostgreSQL](https://www.postgresql.org/download/) installed.

If desired, you can create an isolated installation of the project requirements by creating a [virtual environment](https://docs.python.org/3/library/venv.html#:~:text=A%20virtual%20environment%20is%20a,part%20of%20your%20operating%20system.).



## Create .env for Docker container

Using the `.env.sample` file available as a template, set the values for the user, password and database you want to use with PostgreSQL for this project by creating a new `.env` file in the root directory of this project.

## Create Docker container

Open a terminal emulator, navigate to the root directory of the project and run **`docker-compose -f docker-compose-dev.yml up`** from  to create the container. 
However, if you have a Nvidia GPU, we recommend you to run **`docker-compose -f docker-compose-nvidia.yml up`** for the sake of efficiency with test models and installed dependencies. For this, it is necessary to install the [CUDA Toolkit 12.2' from the official Nvidia Developer website](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exe_local) (You can check your CUDA version pasting this command `nvcc --version` in your terminal). For more information about this, we recommend visiting [page "CUDA (NVIDIA) Installation"](https://github.com/RPA-US/screenrpa/wiki/CUDA-(NVIDIA)-Installation) of this wiki for more information.

This container will be composed of two images:
- screenrpa-screenrpa: Image with the project code and dependencies, mounted in /screenrpa
- db: PostgreSQL image to store the database



## Run the ScreenRPA APP

Continue with the next step [Project initialization](https://github.com/RPA-US/screenrpa/wiki/Project-Initialization) to run the ScreenRPA App.