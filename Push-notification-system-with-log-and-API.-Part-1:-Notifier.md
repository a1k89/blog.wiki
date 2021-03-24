### I want to share my own solution Notification system

* Part 1: **Notifier** application: listen changes from `register` models and create notification
* Part 2: **Pusher** application: listen changes in `Notifier` and send push notification.
* Part 3: **Pusher** application: create notification by some period (periodic tasks)

#### Requirements
* Our `Notification` must be available through `API`
* `Notification` have optional case: `PUSH` (send or not to mobile devices)
* Our application must be separate from other applications (is like as _service_)
* Only one `bridge`: `Django model signals`
* Our application must be work _asynchronous_
* We want to provide different _icons_ to our messages

#### Part 1: Notifier


