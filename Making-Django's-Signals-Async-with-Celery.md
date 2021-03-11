### Prepare
* Django project with long-task logic (for example, push notifications)
* Celery

### Problems
* Django signals synchronous by default
* We must to wait finish transaction
* When long-task user can to wait response from server

### Short
* Configure celery with redis
* Create applications (for example, `notifier`)
* Configure `post_save` signal through `celery` task

### Solution
1. Create `Notifier` app. Add `tasks.py`
2. Add to `tasks.py`:
```python

import uuid
from collections import namedtuple

from django.db.models.signals import post_save

from run_celery import app
from some_apps.models import SomeModel1, SomeModel2, SomeModel3

Notifier = namedtuple('Notifier', 'class_name, identifier')

models = [
  SomeModel1, 
  SomeModel2, 
  SomeModel3
]


def register_models():
    for model in models:
        post_save.connect(_post_save,
                          sender=model,
                          dispatch_uid=uuid.uuid4())


def _post_save(sender, instance, **kwargs):
    notifier = Notifier(class_name=instance.__class__.__name__,
                        identifier=instance.pk)
    _async_post_save_handler.delay(notifier)


@app.task
def _async_post_save_handler(notifier: Notifier):
    """
    Get model and instance from notifier object and then make
    some other logic
    """
```

3. Add to `apps.py`:
```python

from django.apps import AppConfig


class NotifierConfig(AppConfig):
    name = 'notifier'

    def ready(self):
        from apps.notifier.tasks import register_models
        register_models() # here!
```

Save and run django and run celery.

### Conclusion
* Through `celery` you may create async handlers to your Django models
* This solution is great for separated `post_save` logic

