```
{% load staticfiles %}

<head>
   <link href="{% static 'player/style.css' %}" rel="stylesheet">
</head>
```
Instead of writing all html and css by hand, look upp initializr.com and download the bootstrap docs demo. (unselect all optional boxes).
Then, place all the files on the static/<app_name> folder except for the index.html which we'll be using as base for the rest of our templates.
Once its renamed to base.html, get rid of all non essential code and replace with a django block that we can reference later.

```
    <div class="container">
        {% block content %}
        {% endblock %}
    </div>
```