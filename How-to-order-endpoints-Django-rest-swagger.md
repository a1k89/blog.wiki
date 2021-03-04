### Prepare
* Your have a Django with Django rest framework
* You have a [drf-yasg](https://github.com/axnsan12/drf-yasg) library
* You have some endpoints

### Problem
* Finally you have unordered list of endpoints. The big deal for your frontend friends)

### Solution
urls.py
```python
from drf_yasg.inspectors import SwaggerAutoSchema

class CustomAutoSchema(SwaggerAutoSchema):
   def get_tags(self, operation_keys=None):
      tags = self.overrides.get('tags', None) or getattr(self.view, 'tags', [])
      if not tags:
         tags = [operation_keys[0]]
      return tags
```
settings.py
```python
SWAGGER_SETTINGS = {"DEFAULT_AUTO_SCHEMA_CLASS": "path.to.your.CustomAutoSchema"}
```
```python
settings.py

SWAGGER_SETTINGS = {"DEFAULT_AUTO_SCHEMA_CLASS": "path.to.your.CustomAutoSchema"}
```
helper.py
```python
import enum

class Tags(enum.Enum):
    TEST = 'Test endpoints'
    PSY = 'Actions for psy'
    QUESTIONS = 'Questions'
    DIALOGS = 'Dialoges'
```
And finally in your views:
```python
class TestGenericApiView(generics.ListCreateAPIView,
                              generics.GenericAPIView):
    """
    List/create something
    """

    queryset = Test.objects.all()
    serializer_class = TestSerializer
    tags = [Tags.TEST.value] # here

```

Now we have groups of endpoints.
