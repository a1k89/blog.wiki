#### Prepare
* Django project with celery tasks
* `namedtuple` as helper

#### Problems
* When we send namedtuple as argument in celery task got a `list`

#### Solution
To prevent this action you may to use `_asdict()` method of `namedtuple`:

```python
Context = namedtuple('Context', 'module, class_name, instance_identifier, action')

def sync_task():
   ...
   context = Context(module=instance.__module__,
                        class_name=class_name,
                        instance_identifier=instance.pk,
                        action=action)

   _async_post_save_handler.delay(context._asdict()) # Here!
```

```python
some_celery_task.py

@app.task
def _async_post_save_handler(context):
    module = context.get('module')
    class_name = context.get('class_name')
    instance_identifier = context.get('instance_identifier')
    action = context.get('action')
    ...

```