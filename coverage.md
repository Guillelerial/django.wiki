```
coverage run manage.py test
coverage report
```
Remeber to exclude environment and non-relevant files on a .coveragerc file
```
[run]
branch = True
omit = *.virtualenvs/*
       */__init__/*
       */migrations/*
       */urls.py
       */manage.py
       */admin.py
       */apps.py
```