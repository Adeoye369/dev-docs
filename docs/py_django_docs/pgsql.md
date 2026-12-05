# Setting Up Postgresql for Django Database


1. **Install the Latest PostgreSQL Server**
 
    Install the latest database package using the instructions matching your operating system:

    - Ubutu Linux:
    ```bash
    sudo apt update
    sudo apt install postgresql postgresql-contrib
    ```

    - Mac OS:
    ```bash
    brew install postgresql@17
    brew services start postgresql@17
    ```

    - Windows:
    Download from [Postgres official page](https://www.postgresql.org/download/) 

    Run the downloaded *.exe* file. Follow the installation wizard:
     - Copy the path *C:\Program Files\PostgreSQL\18* for installation for env. variable setup
     - **make note of the superuser (postgres) password** you create during the setup.
     - Keep the default port as 5432.
     - Add *C:\Program Files\PostgreSQL\18\bin\\* to system or user environment variable



2. **Initialize Your Database & User**

    - Log into the PostgreSQL terminal (`psql`):
        Open powershell and run(No need for admin log)
        ```sh
        & psql -U postgres # It will prompt you for the superpassword created
        ```
    - Run the SQL commands:
        Once your prompt changes to `postgres=#`, paste and run these queries line-by-line:

        ```bash
        # Create a dedicated database
        CREATE DATABASE my_django_db;

        # Create an application user with a strong password
        CREATE USER my_django_user WITH PASSWORD 'your_secure_password';

        # Option A: Make your django user the absolute owner of the database (Recommended)
        ALTER DATABASE my_django_db OWNER TO my_django_user;

        -- Option B: Keep current ownership but explicitly grant schema write permissions
        GRANT ALL ON SCHEMA public TO my_django_user;

        -- Configure performance and region encoding settings
        ALTER ROLE my_django_user SET client_encoding TO 'utf8';
        ALTER ROLE my_django_user SET default_transaction_isolation TO 'read committed';
        ALTER ROLE my_django_user SET timezone TO 'UTC';

        -- Exit the database interface
        \q
        ```


3. **Install the Database Adapter**
    Ensure your Python virtual environment is active in your PowerShell window, then install the modern Psycopg 3 driver wrapper:
    ```sh
    pip install "psycopg[binary]"
    ```

4. **Configure Django settings.py**
    Open your Django project's settings.py file and update your DATABASES dictionary block to match your credentials:
    ```py title="settings.py"

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'my_django_db',
            'USER': 'my_django_user',
            'PASSWORD': 'your_secure_password',
            'HOST': 'localhost',  # Or '127.0.0.1'
            'PORT': '5432',       # Standard Windows PostgreSQL port
        }
    }

    ```


5. **Sync Database & Test**

    Run your Django management scripts through PowerShell to build your database schema:

    ```sh
    # Apply standard migrations
    python manage.py migrate

    # Create your admin login dashboard account
    python manage.py createsuperuser

    # Start your server
    python manage.py runserver
    ```


##  Grant Schema Permissions

Starting with PostgreSQL 15, security changes stripped the default `CREATE` privilege on the public schema from regular database users.
Because `my_django_user` doesn't explicitly own or have write rights to the public schema inside `my_django_db`, Django breaks when trying to create its foundational django_migrations table.

Here is how to fix it immediately using PowerShell:

```sh
& psql -U postgres

# Enter your password
postgres#= \c my_django_db

-- Option A: Make your django user the absolute owner of the database (Recommended)
ALTER DATABASE my_django_db OWNER TO my_django_user;

-- Option B: Keep current ownership but explicitly grant schema write permissions
GRANT ALL ON SCHEMA public TO my_django_user;

-- Exit psql
\q

```


## Some useful Database query

```sh

# Changing the superuser password
ALTER USER postgres WITH PASSWORD 'your_new_secure_password';

# to list all the databases
\l

# if not logged in and you only just want to show dbs and log out, (password needed)
psql -U postgres -c "\l"


\t
SELECT datname FROM pg_database WHERE datistemplate = false;

```