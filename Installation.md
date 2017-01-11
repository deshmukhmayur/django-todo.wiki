## Requirements

As this is a Django app, you will need a few things pre-installed and pre-configured on your system.

1. Python (Version: 3.5.x)
2. Django (Version: 1.10+)
3. Postgres or MySQL or any other database server (if you wish to use those, or else you are good to go with the Django default SQLite)
4. Working internet connection (only needed for the AngularJS and Bootstrap frameworks)

## Installation

#### Step 1.

Before you install this app, you need to make sure that you have Python installed on your system, particularly Python 3.5+.

To install Python, go to the [Official Python Website][python] to download the latest version of Python.

#### Step 2.

After you are set up with Python, you need to make sure you have pip installed.

Open your command window, and enter `pip -V`

It should display the version of pip that is installed on your system. If it shows an error, then that means that pip is not installed on your system.

To install pip checkout the documentation at [Python Packaging User Guide Documentation][PPUGD].

#### Step 3.

Now you need to install Django Framework. This is what provides the backend for the todo app.

To install Django, open your command window, and enter `pip install django==1.10.4` to install the version used for this app.
But you can also install the latest version by just `pip install django`. Although, I cannot guarantee whether the latest version will support the web app.

## Configuration

#### Step 1.

After installing Django, you just have to create a new project, using `django-admin startproject projectname`

This will create a new directory called 'projectname' in the current working directory.

#### Step 2.

Now copy the 'todo' directory from the git project and paste it inside the 'projectname' directory.

#### Step 3.

Now let's create a route so that the app can be visited through a web browser.

Add the following line inside the URL_PATTERNS list in 'projectname/urls.py' file

```python
urlpatterns = [
    url(r'^todo/', include('todo.urls')),
    # other routes...
]
```

This ensures that the web app can be visited via 'baseurl/todo/'.

#### Step 4.

Now to register the app with the Django project, open the 'settings.py' file from the 'projectname' directory, and add 'todo' inside the INSTALLED_APPS list as such:

```python
# Application definition

INSTALLED_APPS = [
    'todo.apps.TodoConfig',
    # ...
    'django.contrib.admin',
    # other apps
]
```

#### Step 5.

After we have registered Django project, we need to migrate the database. This will create the necessary tables in the database.

```shell
$ django-admin makemigrations
$ django-admin migrate
```

#### Step 6.

The app is finally ready to roll!!

Just enter the following command in the command line to start the server.

```shell
$ django-admin runserver
```

You can view the todo via the link `http://127.0.0.1:8000/todo/`



[python]: https://www.python.org/downloads/
[PPUGD]: https://packaging.python.org/installing/#install-pip-setuptools-and-wheel