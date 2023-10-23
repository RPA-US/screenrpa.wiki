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