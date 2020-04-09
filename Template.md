The idea is not to return html data directly but instead call render ```from django.shortcuts import render``` which is the one in charge of translating templates into html. Render can actually render more types of files. 

A good practice to centralize how views are accessed through the apps is to create a url.py file on your new app <player>
```
from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'home$', views.home)  # $ ensures that the path finishes here
]
```

main app url.py:

``` 
from django.conf.urls import url, include
urlpatterns = [
    url(r'player/', include('player.urls')),
    # The above entry chops anything before 'player/' and then looks up the url on the player app
]

```


# Django language
Django will look up this variable in the context dictionary passed as argument to the render method.
Django also sends the logged user by default.
```
{{user}}
{{ ngames }} 

{% for g in games%}
   <li>Game {{g.id}}; some more fixed text </li>
{% endfor %}

```
