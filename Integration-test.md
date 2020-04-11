## TestCase
```
from django.test import TestCase, Client
from django.contrib.auth.models import User
from django.urls import reverse

classSomeViewTestCase(TestCase):
   def setUp(self):
      # Some set up for all tests to use
      self.client = Client()
      self.rendered_button = '<button class="..." type="..." etc>'

   def test_redirects(self):
      response = self.client.get(self.url) # assume created on setUp()
      self.assertRedirects(response, reverse(<url_by_name>))
   
   def test_valid_template_and_button(self):
      response = self.client.get(self.url)
      self.assertTemplateUsed('register.html')
      self.assertInHTML(self.rendered_button, response.content)

```

## TransactionTestCase
Supports database transactions. Assumes chosen db supports them.
Creates a new db for each test:
1. Removes need for ordered tests
2. Can run tests in parallele
3. Slower as a result


## LiveServerTestCase
Used for remote testing, continuous integration and Thirdparty test tools

Used along selenium, it combines tests on the font and back end by acting over the real web on a local browesr that has the apropiate plugin installed


````
class SomeViewLiveServerTestCase(LiveServerTestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.selenium = WebDriver()
        cls.selenium.implicitly_wait(10)
    @classmethod
    def tearDownClass(cls):
        cls.selenium.quit()
        super().tearDownClass()

    def setUp(self):
        # ....
        AutoFixture(<TargetModel>, field_values = { 'owner': self.user, ...}).create(1)

    def test_login(self):
        # We cannot use force_login here anymore. Instead use selenium
        self.selenium.get(self.live_server_url)
        # Find items on the htm by name or css_selector
        user_input = self.selenium.find_element_by_name('username')
        button = self.selenium.find_element_by_css_selector('button[type="submit"]') 
        # Find attributes if neccessary with something like  button.get_attribute('class')
        button.click()          
```

### Fixtures

Fistures allow us to set a non-empty start point for tests. Therefore, allowing non dependent tests as well.

python manage.py dumdata > <app_name>/fixtures/unit-tests.json
```
class SomeModelTransactionTestCase(TransactionTestCase):
    # Fixtures are reloaded on each test of this class. There is no dependencies from one to another.
    fixtures = ['<app_name>/fixtures/unit-tests.json']
    def test_fixtures_load(self):
        # Good practice to validate that fixtures are loaded
       self.assertTrue(<TargetClass>.objects.count > 0)
```

### AutoFixtures

The advantage of this Thirdparty plugin is that it allow  to use fixtures by code, therefore it'll most likely survive any migration of the db.
Configuration is quiet complex, read the documentation for more cases

```
from autofixture import AutoFixture

def setUp(self):
   self.client = Client()
   self.url = reverse(<url_name>)
   self.user = AutoFixture(User).create(1)[0]
   fixture = AutoFixture(<TargetModel>, field_names= {'owner':self.user})
   self.tasks = fixture.create(10)
```
Good candidates
