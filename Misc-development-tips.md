## Development environment setup

Install Python packages and collect static.
```
pip install -r requirements.txt
python manage.py collectstatic --noinput
```

Collecting staticfiles is automatically done in prod (i.e. debug = False):

goodnight-lead uses Postgres for its database, though any backend supported
by Django should work. For development, your Postgres instance needs to have
a role named "gl_dev" with password "pw" and a database named
"goodnight_lead". gl_dev needs to have CREATEDB permission for testing to work.

To run in debug mode for development, you need to define two environment
variables. You can do this by Adding the following to ~/.bashrc.
```
export GOODNIGHT_LEAD_DEBUG=1
export GOODNIGHT_LEAD_TEMPLATE_DEBUG=1
```

To run the development server:
```
python3 manage.py runserver [bind-address]
```
The development server listens on 127.0.0.1 by default. To host locally and perform mobile testing, you can use
`0.0.0.0` as the bind address.

## Database migrations

Migrating databases with Django 1.8:
```
python manage.py makemigrations gl_site -n migrationName
python manage.py migrate gl_site xxxx_migrationName
```

## Testing

To run unit tests:
```
coverage run --source='.' manage.py test gl_site
```

If tests fail because static files (e.g. css, JS) can't be found, run
`manage.py collectstatic` and try again.

Generating test coverage reports:
```
coverage report
```
or
```
coverage html && open htmlcov/index.html
```

## Style

Please follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) when writing
Python code. For example, use lowercase_with_spaces for variable and function
names. We prefer 'single-quoted strings'.

## Heroku and git

We currently deploy this project on Heroku, though

Adding a Heroku app as a git remote:
```
heroku git:remote -a appName -r remoteName
```

Specifying which app to use with heroku commands:
```
<command> --app <app-name>
```

Pushing a specific branch to heroku:
```
git push -f appName branchName:master
```

Running migrations through Heroku:
```
heroku run python3 manage.py migrate gl_site xxxx_migrationName --app appName
```

Database backups:
https://devcenter.heroku.com/articles/heroku-postgres-backups
