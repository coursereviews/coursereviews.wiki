# Course Reviews

## Developer Setup

This is a [Django](https://www.djangoproject.com/) project.

### Get set up

Clone the repo:

```sh
$ git clone git@github.com:coursereviews/coursereviews.git
```

Install the requirements:

```sh
$ pip install -r reqs/development.txt
```

Setup the sqlite test database:

```sh
$ fab resetdb
```

It's preferable, though not necessary, to install the dependencies and develop in a virtual
environment.  Get started with [virtualenv](http://www.virtualenv.org/en/latest/virtualenv.html)
and [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/).


### Develop

Start a local development server:

```sh
$ python manage.py runserver
```
