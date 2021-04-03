#### Prepare
* You have a Django project and ready to deploy it
* You have a many private keys: 
    * Database username/password
    * Twilio username/password 
    * Django `SECRET_KEY` 
    * Another private keys from any services

Yes, you may to save variable directly in your code. **But this is a bad practice**. Because you use Github or another *git solution and save transfer private data from it not safety!

But, we have a good choice: **Environment variables** 
```python
import os

os.environ['MY_VAR'] = 'Private value' # Set key-value
my_var = os.environ.get('MY_VAR') # return 'Private value'
```
But if we restart server we loose `Environment variables`. To resolve it we may to save `Environment variables` to your .bashrc file (or .zhrc).

I like to use `zch`. Please add to your `~/.zhrc` file:
```
...

export MY_VAR="Private value"
```
Now reread `.zhrc`:
```
source ~/.zhrc
```
Good. Now if we want to read our variable:
```python
import os

my_var = os.environ.get('MY_VAR') # return 'Private value'
```

For Django you may to use useful wrapper: [django-environ](https://github.com/joke2k/django-environ)



