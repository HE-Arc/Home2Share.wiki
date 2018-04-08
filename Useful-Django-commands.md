# Python Env

**Creation**
```
python -m venv /path/to/project/your_env_name
```

**Enable Your Env**
```
your_env_name/Scripts/activate
```

**Save Requirements**
```
pip freeze > requirements.txt
```

**Install Requirements**
```
pip install -r requirements.txt
```

# Django

## Useful Links
* [Django Documentation "Your First App"](https://docs.djangoproject.com/fr/2.0/intro/tutorial01/)
* [Django Documentation "django-admin et manage.py"](https://docs.djangoproject.com/fr/1.11/ref/django-admin/)

## Quick Start

### New Project

**Project Creation**
```
django-admin startproject projectName
```

**New App Creation**
```
python manage.py startapp app_name
```
Add your app name to __INSTALLED_APPS__ inside __settings.py__

### Migrations

**Create New Migrations Files**
```
python manage.py makemigrations
```

**To See Migrations Request (SQL)**
```
python manage.py sqlmigrate your_app_name your_migration_name
```

**Apply Migrations Files**
```
python manage.py migrate
```

### Fixtures

[Coderwall : Django dumpdata and loaddata](https://coderwall.com/p/mvsoyg/django-dumpdata-and-loaddata)

**To Save All Your Data Into A JSON File**

The best place to create your fixtures files is inside a directory named __fixtures__ inside your app.

It's important to exclude _auth.permission_ and _contenttypes_ to load your file without conflicts.
```
python manage.py dumpdata --exclude auth.permission --exclude contenttypes --indent=2 > db.json
```

**To Load A JSON File Containing Data**
```
python manage.py loaddata db.json
```

### Superuser and Models

**Superuser Creation**

```
python manage.py createsuperuser
```

**Models**

In order to see your new models inside the administation panel you have to add them inside _admin.py_ file (in your app).






