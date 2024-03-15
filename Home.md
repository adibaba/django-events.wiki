## Installation notes for Ubuntu/Debian systems

If you get warnings, e.g.

- `django.core.exceptions.ImproperlyConfigured: Error loading MySQLdb module.`

Make sure the required packages are installed on your system, e.g.

- `python3-mysqldb` and maybe `python3-dev default-libmysqlclient-dev`

If you get warnings, e.g.

- `django.core.exceptions.ImproperlyConfigured: Error loading psycopg2 or psycopg module`

Make sure the required packages are installed on your system, e.g.

- `python3-psycopg2`

## Change default passwords

You can use [set_password](https://docs.djangoproject.com/en/4.2/topics/auth/customizing/#django.contrib.auth.models.AbstractBaseUser.set_password) to create a hashed password in order to modify the [fixtures](https://github.com/adibaba/django-events/blob/main/events/fixtures/examples/0001_user.xml).

```python
request.user.set_password('django')
request.user.save()
print("Password changed", request.user)
```