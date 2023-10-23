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
However, if you have a Nvidia GPU, we recommend you to run **`docker-compose -f docker-compose-nvidia.yml up`** for the sake of efficiency with test models and installed dependencies. For this, it is necessary to install the [CUDA Toolkit 12.2' from the official Nvidia Developer website](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exe_local) (You can check your CUDA version pasting this command `nvcc --version` in your terminal). For more information about this, we recommend you to visit the section (SECTION IN PROGRESS).

This container will be composed of two images:
- Rim-dev: Image with the project code and dependencies, mounted in /rim
- db: PostgreSQL image to store the database

## Open the project

To access the contents of the container, you can use Visual Studio Code or any other IDE with support for it.

For Visual Studio Code, install the [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) extension, navigate to its tab, and inside the container you just created you will see the diferent images that compose it. Right click on the rim image and select Attach to Visual Studio Code.

Once a new window has popped up, wait until the container is fully loaded, then click on open directory and select `/rim` as the target path.

Finally, install the [Python extension ](https://marketplace.visualstudio.com/items?itemName=ms-python.python) inside the container.

## Configuration DB
Firstly, you need configure the Database for the project. To do this, create a new *.env* file in the folder *rim/core* with the following contents:
```
DB_NAME=<database_name>  
DB_HOST=db
DB_PORT=5432
DB_USER=<user> 
DB_PASSWORD=<password> 
DJANGO_SETTINGS_MODULE=core.settings
METADATA_PATH=/screenrpa/resources/metadata
API_VERSION=api/v1/
GUI_COMPONENTS_DETECTION_CROPPING_THRESHOLD=2
GAZE_MINIMUM_TIME_STARING=10
RESULTS_TIMES_FORMAT=seconds
DECISION_TREE_TRAINING_FOLDERNAME=decision-tree
GUI_QUANTITY_DIFFERENCE=1
PLOT_DECISION_TREES=FALSE
SCENARIO_NESTED_FOLDER=FALSE
SEVERAL_ITERATIONS=2
DEBUG=True
FIXATION_DURATION_THRESHOLD=10
FLATTENED_DATASET_NAME=flattened_dataset
DECISION_TREE_TRAINING_ITERATIONS=10
EMAIL_HOST_USER=agosuirpa@gmail.com
EMAIL_HOST_PASSWORD=<email_host_password>
DISABLE_MULTITHREADING=False
```
DB_NAME, DB_USER, and DB_PASSWORD correspond to the parameters set in the .env file created in the project's root directory to create the Docker container.

## Run the ScreenRPA APP

Continue with the next step [Project initialization](https://github.com/RPA-US/screenrpa/wiki/Project-Initialization) to run the ScreenRPA App.