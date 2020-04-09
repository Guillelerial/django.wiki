# Summary
Queries are lazy. This means that no actual sql code will be executed until it's actually used. 
Futher more, in case of having extra information from other tables within one model object, it will not be fetch unless trully used
``` 
# go check the model API
model.objects.get(pk=1) # This will throw an exception if it cannot retrieve exaclty one object
model.objects.all()  
model.objects.<filter>/<exclude>(<column>=<condition>) # Finds objects with <condition> on the column <name> and return all/the rest
```

# Some useful queries

double underscore is a special feature of django
<foreign_key>__<table_to_look_up>

```g_list = models.Game.objects.filter(second_player__username='bob')```

Here we are using the second_player field (which is on the Game Object) as
a foreign key on the users table.
Fetch all games where bob is the second player

```
# Make a move
m = models.Move(x=0, y=1, comment="something", by_first_player=True, game=g)
m.save()
```
The relationship from the move side is one to one but, on the game side is one to many since
we will have multiple moves for the same game.
Since we didn't specify a name for such relationship, django creates move_set
Any model have all the filter, exclude etc methods available. Here as well.
