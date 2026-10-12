# Production Notes


1. **Install django-environ**

    Make sure your virtual environment is activated in your PowerShell terminal, then install the package:

    ```sh
    python -m pip install django-environ
    ```


2. **Create Your `.env` File**

    In your project's root directory (the same folder where your `manage.py` file lives), create a new file named exactly `.env`.
    Open it and add your secrets like this:

    ```sh
        DEBUG=True
        SECRET_KEY=your-actual-django-secret-key-goes-here
        DB_NAME=foody_db
        DB_USER=postgres
        DB_PASSWORD=your_actual_postgres_password
        DB_HOST=127.0.0.1
        DB_PORT=5432   
    ```


 3. **Update settings.py to Read the `.env` File**

    Open your `settings.py` file. At the very top of the file (right below your other imports), initialize django-environ to load your values:

    ```py title="settings.py"
    import environ
    import os
    from pathlib import Path

    # Build paths inside the project like this: BASE_DIR / 'subdir'.
    BASE_DIR = Path(__file__).resolve().parent.parent

    # Initialize environ
    env = environ.Env(
        # set casting and default values
        DEBUG=(bool, False)
    )

    # Read the .env file
    environ.Env.read_env(os.path.join(BASE_DIR, '.env'))

    ```


4. **Swap Out the Hardcoded Secrets**

    Now, find your existing `SECRET_KEY`, `DEBUG`, and `DATABASES` settings inside `settings.py` and replace them to pull from the env object instead:

    ```py title="settings.py"
        # Pull Secret Key from .env
    SECRET_KEY = env('SECRET_KEY')

    # Pull Debug status from .env (defaults to False if not found)
    DEBUG = env('DEBUG')

    # Update Databases to pull from .env
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': env('DB_NAME'),
            'USER': env('DB_USER'),
            'PASSWORD': env('DB_PASSWORD'),
            'HOST': env('DB_HOST'),
            'PORT': env('DB_PORT'),
        }
    }

    ```

python.terminal.useEnvFile

For Render:

Build Command:
`pip install -r requirements.txt && python manage.py collectstatic --noinput`

Start Command:
`gunicorn my_project.wsgi:application`

Start Command: Runs your app via Gunicorn (replace `my_project` with your actual Django project folder name containing `wsgi.py`):

Prodman 

```py title="prodman/settings.py"

# Remove the debug* from INSTALLED_APPS and MIDDLEWARE

INSTALLED_APPS = [
    "prodman",
    'poll.apps.PollConfig',
    # every other installed apps
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
     'whitenoise.middleware.WhiteNoiseMiddleware',
    # All other middleware
]

if DEBUG:
    INSTALLED_APPS.append('debug_toolbar')
    MIDDLEWARE.append('debug_toolbar.middleware.DebugToolbarMiddleware')
    INTERNAL_IPS = ['127.0.0.1', 'localhost']

```
