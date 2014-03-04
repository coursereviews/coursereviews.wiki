# Course Reviews

## Settings

There are settings for development, production, and staging.

- [development.py](https://github.com/coursereviews/coursereviews/blob/master/coursereviews/settings/development.py)
- [production.py](https://github.com/coursereviews/coursereviews/blob/master/coursereviews/settings/production.py)
- [staging.py](https://github.com/coursereviews/coursereviews/blob/master/coursereviews/settings/staging.py)

The [common.py](https://github.com/coursereviews/coursereviews/blob/master/coursereviews/settings/common.py)
settings file is imported into each of the others.

### Staging

Set `DJANGO_SETTINGS_MODULE` in [manage.py](https://github.com/coursereviews/coursereviews/blob/master/manage.py)
to `coursereviews.settings.staging` to use staging settings in your development environment.

### Secrets

Don't store secret ids and keys in settings files.  If you have to put them
somewhere to develop, don't commit them into version control.
