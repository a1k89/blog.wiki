#### Prepare
* Now we have our `notifier` and `pusher` applications
* We have 2 periodic tasks
    * Check balance of each user and create notification if they have less then 5 
    * Check user subscription date

#### Short description
* Create new `celery tasks`
* Set tasks schedule in `settings.py`

### Solution
1. In `app.services` create new file `periodic.py`
2. Add:
```python

```