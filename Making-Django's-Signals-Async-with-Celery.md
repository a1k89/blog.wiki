#### Prepare
* Django project with _long-task logic_ (for example, push notifications to mobile clients)
* Celery with any backends

#### Problems
* Django signals _synchronous_ by default
* We must to wait when transaction completed
* Clients can to wait response for a long time

#### Short description
* Configure celery
* Create application (for example, `notifier`)
* Configure `post_save` signal through `celery` task
* Configure `AppConfig` to load function

#### Detail
1. Create `notifier` applications
2. Add `tasks.py`
```python
tasks.py

import uuid
from collections import namedtuple

from django.db.models.signals import post_save

from run_celery import app
from some_apps.models import SomeModel1, SomeModel2, SomeModel3

Notifier = namedtuple('Notifier', 'class_name identifier')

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
notifier/apps.py`

from django.apps import AppConfig


class NotifierConfig(AppConfig):
    name = 'notifier'

    def ready(self):
        from apps.notifier.tasks import register_models
        register_models() # here!
```

Save and run Django and run celery.

#### Conclusion
* `celery` help you create async handlers to your Django models
* Solution is great to separate `post_save` and async logic

**Thanks for reading**

