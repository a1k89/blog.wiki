### I want to share my own solution Notification system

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
* User only Django `post_save` signal
* Our application must work _asynchronous_
* We want to provide different _icons_, title, body, data to push message

#### Part 1: Notifier


