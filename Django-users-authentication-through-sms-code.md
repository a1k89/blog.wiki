Hello, everyone.
I want to share how to authenticate users in Django through sms code. 

All code available [here](https://github.com/a1k89/django-rest-sms-auth)

#### Prepare
* Django project with ready-to-use `celery` application
* We want to provide _sign-in/sign-up_ users through SMS code
* Any sms provider to use. On debug mode use constant code
* Configurable sms code length
* Only one endpoint to sign-in/sign-up
* Extra: change phone number with confirmation

#### Work
1. 

