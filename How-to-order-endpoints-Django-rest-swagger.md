### Prepare
* Your have a Django with Django rest framework
* You have a [drf-yasg](https://github.com/axnsan12/drf-yasg) library
* You have some endpoints

### Problem
* Unordered list of endpoints and upset frontend developers

### Solution
urls.py
```python
from drf_yasg.inspectors import SwaggerAutoSchema

class OrderedSwaggerAutoSchema(SwaggerAutoSchema):
   def get_tags(self, operation_keys=None):
      tags = self.overrides.get('tags', None) or getattr(self.view, 'tags', [])
      if not tags:
         tags = [operation_keys[0]]
      return tags
```
settings.py
```python
SWAGGER_SETTINGS = {"DEFAULT_AUTO_SCHEMA_CLASS": "path.to.your.OrderedSwaggerAutoSchema"}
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
