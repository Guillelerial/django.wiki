# Models
Models let us allow us to persist data on db through OOP.
Everytime we want to update the db with any new property of our models:
1. `python manage.py makemigrations` --> creates a migration file. The most relevant data in it is the depedencies variable. Modify as desired and watch out during refactoring of migrations name
2. `python manage.py sqlmigrate <appname> <migration_file_name>` --> Inspect the resulted sql queries for the db we'd are updating against
Define fields for the table row.

Models represented y default with the output of `__str__()`. Overwrite it to achive a more readable table.

## Model Fileds
1. They are all not null by default unless specified (null = False). For that we should give an initial value
2. Type needs to be synced with the backend DB 
3. Fields are class properties (not inside the `__init__()`)
4. Setting blank=True allow us to have empty values in forms. Notice that this implays that are nor db-related
5. Common arguments pass for field: column_name='something'
6. Specific arguments for some fields: auto_now = True

# Migrations 
Migration scripts allow us to change the Model tables with new attributes.

`python  manager.py showmigration ` --> `python manage.py migrate` 

You are trying to add a non-nullable field 'status' to game without a default; we can't do that (the database needs something to populate existing rows).
Please select a fix:
 1) Provide a one-off default now (will be set on all existing rows with a null value for this column)
 2) Quit, and let me add a default in models.py

More advance migrations scripts are to be coded to allow backwards compatibility and things like that

# Apps
App oriented programming ease reusability of models.
Create one from the main python folder (where manage.py is at)
` python manage.py startapp <name>`

Add to the main settings.py file:

`INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'gameplay'
]`

Run makemigrations + migrate