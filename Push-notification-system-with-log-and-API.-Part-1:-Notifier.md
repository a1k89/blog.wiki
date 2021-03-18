#### Prepare
* ![image preview ](https://en.wikipedia.org/wiki/Image#/media/File:Image_created_with_a_mobile_phone.png)
* Django project with DRF
* We want to send push notifications on some event
* We want to provide API to get notifications
* We want to configure: event with `api` or `push` (or `both`)

#### Problems
* Which point to connect our `notifier` app with Django?
* Our `notifier` work as a separate app. And only listen `Django signals`

#### Short description
* Make `Django signals` as asynchronous
* Make `Notification` model to save our notifications
* We can use `post_save` Django signal to catch changes from models
* We must to finish synchronous action (`Django signals`) as fast as possible
* All logic will be processed in asynchronous task

#### Solution
##### As example I want to send push notification when user create new `Page` instance (our blog system)
1. Create `notifier` Django app
2. Create `tasks.py` file. We must to provide asynchronous work to our module
```python
tasks

import uuid

from django.db.models.signals import post_save
from django.contrib.auth import get_user_model
from django.apps import apps

from run_celery import app
from apps.blog.models import Page

from .conf import *

models = [
    Page,
    get_user_model()
]


def register_models():
    for model in models:
        post_save.connect(_post_save,
                          sender=model,
                          dispatch_uid=uuid.uuid4())


def _post_save(sender, instance, **kwargs):
    class_name = instance.__class__.__name__
    action = f'{class_name}_POST_SAVE'.upper()
    context = {}
    _async_post_save_handler.delay(context)


@app.task
def _async_post_save_handler(context):
    perform_action(context)


def perform_action(context):
    pass

```
Ok. Now we have a point to check instance creations and send some `context` from `django signals` to `celery task`

3. Now we add our `register_models` function to auto load.
```python
notifier.apps

from django.apps import AppConfig


class NotifierConfig(AppConfig):
    name = 'apps.notifier'

    def ready(self):
        from apps.notifier.tasks import register_models
        register_models() # Here!
```
And add our config to __init__:
```python
apps.__init__

default_app_config = 'apps.notifier.apps.NotifierConfig'
```

4. The next step. 

As you can see our `_post_save` method have `context` variable. 
This is a bridge from synchronous `_post_save` and asynchronous `_async_post_save_handler` functions. 
I like to use `collections.namedtuple`. Add `Context` `namedtuple` with: 
* module - model module attribute
* class_name - instance class name
* instance_identifier - identifier for our instance
* action - value from `enum`: NotifierAction

```python
apps.conf

from collections import namedtuple


Context = namedtuple('Context', 'module '
                                'class_name '
                                'instance_identifier '
                                'action')

class NotifierAction(Enum):
    PAGE_POST_SAVE = 'PAGE_POST_SAVE'
    USER_POST_SAVE = 'USER_POST_SAVE'

```
Finally, change our `_post_save` method:

```python

def _post_save(sender, instance, **kwargs):
    class_name = instance.__class__.__name__
    action = f'{class_name}_POST_SAVE'.upper()

    context = Context(module=instance.__module__,
                        class_name=class_name,
                        instance_identifier=instance.pk,
                        action=action)

    _async_post_save_handler.delay(context._asdict())

```

5. Get `Context` in `perform_action` asynchronous function:
```python

def perform_action(context):
    module = context.get('module')
    class_name = context.get('class_name')
    instance_identifier = context.get('instance_identifier')
    action = context.get('action')

    module = module.split('.')[1]
    model = apps.get_model(app_label=module,
                           model_name=class_name)

    instance = model.objects\
        .filter(pk=instance_identifier)\
        .first()

    if instance is None:
        return

```

Ok. On this breakpoint we have:
* Asynchronous `post_save` actions
* `perform_action` with:
   * instance module
   * instance class name
   * instance identifier
   * action

The next step: add `Notification` model and save our `Context`

6. Create `Notification` model and service-manager:
```python
notifier.models

class Notification(models.Model):
    uid = models.UUIDField(default=uuid.uuid4,
                           editable=True,
                           unique=True)

    name = models.CharField(max_length=250)
    body = models.CharField( max_length=250)

    recipients = models.ManyToManyField(get_user_model())

    is_sended = models.BooleanField(default=False)
    is_notify_screen = models.BooleanField(default=True)
    is_push = models.BooleanField(default=True)

    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ('created_at',)

    def __str__(self):
        return self.name

    def __repr__(self):
        return self.__str__()
```

```python
notifier.services.notification:

from ..models import Notification
from django.contrib.auth import get_user_model

User = get_user_model()


class NotificationService:
    def create(self, data):
        notification = Notification.objects.create(
            name=data.title,
            body=data.body,
            is_notify_screen=data.is_screen,
            is_push=data.is_push
        )

        if notification:
            for recipient in data.recipients:
                user = User.objects\
                    .filter(uid=recipient)\
                    .first()
                if user is not None:
                    notification.recipients.add(user)
```

7. The next: create simple fabric method to create `Data`:
```python
notifier.conf:
from abc import ABC, abstractmethod

Data = namedtuple('Data', 'title body client_action recipients is_screen is_push')

class ContextFactory(ABC):
    def __init__(self, instance, action):
        self.instance = instance
        self.action = action

    @abstractmethod
    def create_context(self) -> Data:
        pass


```

