# Core blocks

1. ORM: Object relation mapping API: Create pyhton classes to represent database states.
2. URL Mapping
3. Template language. You can create HTMl code with very little programming
4. Forms
5. Admin
6. Packages

# Principles:

Productivity: Don't repeat yourself --> loosely linked blocks
Model --> represents data. Maps model classes to database tables
View --> takes HTTP request and returns response; May call Template and/or Model
Template --> Generate HTML; Purely for presentation and interaction with user. Present logic only

# Prerequisites

1. Django 2.0 (@2017) only supports Python 3.6+
2. Easy initial set up: django-admin startproject <name-of-project>
3. Start the server: python manage.py runserver. Check state on http://localhost:8000/
