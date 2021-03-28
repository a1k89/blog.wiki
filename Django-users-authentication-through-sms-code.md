Hello, everyone.
I want to share how to authenticate users in Django through sms code. 

All code and demo available [here](https://github.com/a1k89/django-rest-sms-auth) and in this article I talk only the core and main things.


#### Prepare
* Django project with ready-to-use `celery` application
* We want to provide _sign-in/sign-up_ users through SMS code
* Any sms provider to use. On debug mode use constant code
* Configurable sms code length
* Only one endpoint to sign-in/sign-up
* Extra: change phone number with confirmation

#### Work
1. Inside your Django project add new application. For example, `smsauth` and create models.py:
```python
class PhoneCode(models.Model):
    """
    After validation save phone code instance
    """

    phone_number = PhoneNumberField(unique=True)
    owner = models.ForeignKey(get_user_model(),
                              null=True,
                              on_delete=models.CASCADE)
    code = models.PositiveIntegerField(default=random_code)
    valid_to = models.DateTimeField(default=valid_to)
    created_at = models.DateTimeField(auto_now_add=True)
```

