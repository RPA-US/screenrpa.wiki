## Before run
For development in Windows, make sure you have [Docker](https://docs.docker.com/desktop/install/windows-install/) installed and working. You also need to have [Windows Subsystem for Linux (WSL) enabled](https://www.tenforums.com/tutorials/46769-enable-disable-windows-subsystem-linux-wsl-windows-10-a.html) if you do not have it by default.  On Linux this is optional, since all Python packages on this project are compatible with it.

Remind: If you are going to run this on your local machine (not a container), you need to have [Python](https://www.python.org/downloads/) and [PostgreSQL](https://www.postgresql.org/download/) installed.

If desired, you can create an isolated installation of the project requirements by creating a [virtual environment](https://docs.python.org/3/library/venv.html#:~:text=A%20virtual%20environment%20is%20a,part%20of%20your%20operating%20system.).

## Create .env for Docker container

Using the `.env.sample` file available as a template, set the values for the user, password and database you want to use with PostgreSQL for this project by creating a new `.env` file in the root directory of this project.

## Create docker container

Open a terminal emulator, navigate to the root directory of the project and run **`docker-compose -f docker-compose-dev.yml up`** from  to create the container. 
However, if you have a Nvidia GPU, we recommend you to run **`docker-compose -f docker-compose-nvidia.yml up`** for the sake of efficiency with test models and installed dependencies. For this, it is necessary to install the [CUDA Toolkit 12.2' from the official Nvidia Developer website](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exe_local).
Remember to have both the 'docker-compose-nvidia.yml' file and the 'dev.nvidia.DockerFile' in the project's root folder.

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
DB_NAME=<database_name>   "Your POSTGRES_DB from your 'rootProject'/.env"
DB_HOST=db
DB_PORT=5432
DB_USER=<user> "Your POSTGRES_USER from your 'rootProject'/.env"
DB_PASSWORD=<password> "Your POSTGRES_PASSWORD from your 'rootProject'/.env"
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
EMAIL_HOST_PASSWORD=tsbytcpnncmhshoj
DISABLE_MULTITHREADING=False
```
DB_NAME, DB_USER, and DB_PASSWORD correspond to the parameters set in the .env file created in the project's root directory to create the Docker container.

## Project initialization

In the project directory, open a terminal and run:

**`source ./venv/bin/activate`**

Activate the python virtual environment in which we have all our project dependencies installed.

**`pip install -r requirements.txt`**

Install the Python dependencies listed in the "requirements.txt" file.

**`python manage.py makemigrations`**

To create a DB model. 

**`python manage.py makemigrations apps_chefboost apps_authentication apps_analyzer apps_behaviourmonitoring apps_featureextraction apps_processdiscovery apps_decisiondiscovery apps_reporting`**

To create all the DB models 

**`python manage.py migrate`**

To insert initial data in DB.

**`python manage.py runserver`**

Runs the app in the debug mode. If you want to init in deploy mode, change in the *rim/settings.py* file, the *DEBUG* mode attribute to False.

**`python manage.py createsuperuser`**

If you do not have db_populate.json in the `configuration/` folder, you can create a "super user" to access ScreenRPA webapp.

**`redis-server`**

Initialize the redis server as your celery broker.

**`python -m celery -A rim worker --concurrency 1`**

Starts the celery worker for the rim application, with 1 being the number of celery tasks that can be executed simultaneously.

Celery, on pair with redis, is used on this project to isolate the execution of time and resource intensive tasks in different virtual threads, give the ability to set up a queue for them and limit the amount of simultaneous resource intensive processes executed.

## Learn More

You can learn more about the deploy of the aplication backend in the [Django documentation](https://docs.djangoproject.com/en/4.0/).

You can learn more about distributed tasks queues in the [Celery documentation](https://docs.celeryq.dev/en/stable/)

## Configure git repository

In the case that the git repository has not been properly configured by default, run the following command while on the project root directory:

**`git checkout -t origin/<branch_name>`**

## Run a test experiment
We will run a test experiment to make sure everything was set up properly. To run an experiment you will need to copy the `rim-resources` folder into the the `/rim` directory in the container, and change the name from `rim-resources` to `resources`.

Execute the commands of the project initialization section to run the project.

Open Postman or any other software that lets you send requests via http.

Create a POST request to http://127.0.0.1:8000/case-study/api/ and copy this JSON into the body of the request:
```
{
    "user": "1",
    "title": "Eyetrack Real-life Screenshots",
    "description": "Real-life Case Study (sizes: 25,50)",
    "exp_foldername": "gaze4",
    "decision_point_activity": "4_D",
    "gui_class_success_regex": "CheckBox_4_D and ImageView_2_B",
    "exp_folder_complete_path": "/rim/resources/gaze4",
    "scenarios_to_study": ["gaze4"],
    "special_colnames": {
        "Case": "Case",
        "Activity": "ocel:activity",
        "Screenshot": "ocel:screenshot:name", 
        "Variant": "ocel:",
        "Timestamp": "ocel:timestamp"
    },
    "ui_elements_classification_image_shape": [64, 64, 3],
    "ui_elements_classification_classes": [
        "Button",
        "Checkbox",
        "CheckedTextView",
        "EditText",
        "ImageButton",
        "ImageView",
        "NumberPicker",
        "RadioButton",
        "RatingBar",
        "SeekBar",
        "Spinner",
        "Switch",
        "TextView",
        "ToggleButton"],
    "text_classname":"text",
    "target_label":"Variant",
    "scenarios_to_skip": null,
    "phases_to_execute": {
        "ui_elements_detection": {
            "user": "1",
            "add_words_columns": false,
            "input_filename": "Recording_20230404_1459.mht",
            "type": "rpa-us",
            "skip": false
        }
    }
}
```
This request will take some time to execute, but if everything was done correctly, you will recieve the following message:
```json
{
    "message": "Case Study generated"
}
``` 