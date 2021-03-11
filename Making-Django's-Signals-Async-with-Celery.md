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
<script src="https://gist.github.com/a1k89/dea835731cc1da9b789e05ad589cfaf7.js"></script>