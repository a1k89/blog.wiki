#### Prepare
* Django project with long-time-actions (send email, send SMS)

#### Problems
* Send email or send sms take a time
* Django synchronous by default. If we send request (for example, through API) we must to wait until actions completed

#### Short
* Install broker (redis) globally
* Install celery python library
* Configure celery in `settings`
* Write some `async` function
* Run celery through command in console

#### Detail
1. Install `Redis`:
```
sudo apt install redis-server
```
Check:
```
➜  ~ redis-cli
127.0.0.1:6379> ping
PONG
127.0.0.1:6379> 
```
2. Install `celery` through `pip`
```
pip install celery
```
3. Create config file. Please don't name as `celery`. Type `run_celery`
run_celery.py
```
from __future__ import absolute_import, unicode_literals
import os
from celery import Celery
from django.conf import settings

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'settings')
app = Celery('my_celery_application')
app.config_from_object('django.conf:settings')
```

4. In `settings.py`
```
BROKER_URL = 'redis://127.0.0.1:6379/0'
CELERY_RESULT_BACKEND = 'redis://127.0.0.1:6379'
CELERY_ACCEPT_CONTENT = ['application/json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'
```
5. Check all:
```
(ienv) ➜  project git:(master) ✗ celery -A run_celery worker -l info
 
 -------------- celery@MacBook-Pro-User1.local v5.0.2 (singularity)
--- ***** ----- 
-- ******* ---- macOS-10.16-x86_64-i386-64bit 2021-02-14 13:26:14
- *** --- * --- 
- ** ---------- [config]
- ** ---------- .> app:         ptt:0x7fe9f133c2e0
- ** ---------- .> transport:   redis://127.0.0.1:6379/0
- ** ---------- .> results:     redis://127.0.0.1:6379/
- *** --- * --- .> concurrency: 8 (prefork)
-- ******* ---- .> task events: OFF (enable -E to monitor tasks in this worker)
--- ***** ----- 
 -------------- [queues]
                .> celery           exchange=celery(direct) key=celery
                

[tasks]
  . apps.centrifuge.centrifuge.send_sms_async

```
6. Write you async task:
tasks.py
```
from run_celery import app

from django.conf import settings

from .models import PhoneCode

@app.task
def send_sms_async(identifier: int):
    code = PhoneCode.objects.filter(pk=identifier).first()
    if code:
        provider: SMSProviderBase = Test()
        provider.send_private_sms(code.phone, code.code)
```

#### Conslusion
* Celery with redis (or another backend) is a good way for your asynchronous django projects. 
* You may create as many tasks as you wish
* You may choose a class-way for celery tasks
* Use celery monitoring tool - [flower](https://flower.readthedocs.io/en/latest/) to control your asynchronous tasks

