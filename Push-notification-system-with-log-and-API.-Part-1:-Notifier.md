### I want to share my solution of Notification system

Notification system consist of 2 separated modules:
1. `Notifier` - listen changes from models and fill notification model. With Rest API and asynchronous processes.
2. `Pusher` - listen changes from `Notifier` and send push notification to ios/android device (if required)

* Part 1: **Notifier** application
* Part 2: **Pusher** application. Push after notification created
* Part 3: **Pusher** application. Periodic tasks and push message

#### Requirements
* Our `Notification` must be available through `API`
* `Notification` have optional case: `PUSH` (send or not to mobile devices)
* Our application must be separate from other applications (is like as _service_)
* Use only Django `post_save` signal
* Our application must work _asynchronous_
* We want to provide different _icons_, title, body and data on a push message


#### Part 1: Notifier
1. Firstly, create `notifier` application inside Django project
2. Create Notification model:
```python
class Notification(models.Model):
    uid = models.UUIDField(default=uuid.uuid4,
                           editable=True,
                           unique=True)
    name = models.CharField(max_length=250)
    body = models.CharField(max_length=250)
    recipients = models.ManyToManyField(get_user_model())
    is_notify_screen = models.BooleanField(default=True)
    is_push = models.BooleanField(default=True)
    client_action = models.CharField(choices=ClientAction.choices,
                                     default=ClientAction.NONE,
                                     max_length=250)

    icon = models.CharField(blank=True,
                            max_length=250,
                            choices=Icon.choices,
                            default=Icon.INFO)
```
3. Register models.
Now we want to register models and connect it with `post_save` signal.
For example, I want create notifications for models: `Article` and `DialogMessage` and `Gift`. Also, we must to user `celery` after `post_save` signal completed. `@app.task` - celery application in your Django project

```python
notifier.tasks.tasks:

models = [
    DialogMessage,
    Question,
    Gift,
]

def register_models():
    for model in models:
        post_save.connect(_post_save,
                          sender=model,
                          dispatch_uid=uuid.uuid4())


def _post_save(sender, instance, **kwargs):
    """
    Handler for our post_save. 
    PostSaveContext is a namedtuple - context from sync post_save to async post_save handler
    
    """
    created = kwargs.get('created')
    if not created:
        return

    class_name = instance.__class__.__name__
    action = f'{class_name}_POST_SAVE'.upper()

    post_save_context = PostSaveContext(module=instance.__module__,
                                        class_name=class_name,
                                        instance_identifier=instance.pk,
                                        action=action)

    transaction.on_commit(
        lambda: _async_post_save_handler.delay(post_save_context._asdict())
    )


@app.task
def _async_post_save_handler(post_save_context):
    perform_action(post_save_context)


def perform_action(post_save_context):
    """
    The core of notifier 
    
    """
    module = post_save_context.get('module')
    class_name = post_save_context.get('class_name')
    instance_identifier = post_save_context.get('instance_identifier')
    action = post_save_context.get('action')

    module = module.split('.')[1]
    model = apps.get_model(app_label=module,
                           model_name=class_name)

    instance = model.objects \
        .filter(pk=instance_identifier) \
        .first()

    if instance is None:
        return

```

