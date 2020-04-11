Django allow distributed tests along the present apps. Files only need to have the form test***.py

django.test.SimpleTestCase extends unittest.TestCase but allow asserting on template rendering, http responses, redirect, json format input and output etc

```
python manage.py test <path.to.tests>
```

Main class to use would be:
````
from django.test import SimpleTestCase
from unittest import TestCase
```

Addtionally, some useful resources considerations include
```
from django.conf import settings  # We cannot import our own settings directly
from django.core.exceptions import ValidationError 

"""
Notice that we are only catching the ValidationError to report that it was not
expected to fail. 
There is a difference between a test that fails and one that throws an exception.
"""
try:
    some_method_that_shouldnt_fail(**valid_params)
except ValidationError:
    self.fail("Unexpected ValidationError")

# This assert comes with the django wrapper SimpleTestCase.
with self.assertRaisesMessage(ValidationError, expected_message):
    validator.validate(invalid_password)

```