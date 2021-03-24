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


