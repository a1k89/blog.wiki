#### Prepare
* For example, you have existing Django `User` model
* You want to add new unique field. For example, `referal_code`
* If simple add unique field and run `migrate` command - you got error (because some instances already exist)

#### Variants
1. Add `None` to field. Make migrations. Fill existing rows unique values and then add unique=True. Make migrations again
2. Via migrations.

#### Solution
I choose variant number 2.
1. Add field to model 
```python
referal_code = models.CharField(editable=False,
                                default=referal_code_generator,
                                unique=True,
                                max_length=100)
```
2. Run `makemigrations`
3. Then, generate two empty migrations
```python 
makemigrations myapp --empty twice
```
4. In a first migration change unique to null:
```python
...
operations = [
        migrations.AddField(
            model_name='user',
            name='referal_code',
            field=models.CharField(default=apps.user.utils.referal_code_generator, editable=False,
                                   max_length=100,
                                   null=True),
        ),
    ]
```
5. To the last migration please add (copy original code from first migration):
```python
  migrations.AlterField(
            model_name='user',
            name='referal_code',
            field=models.CharField(default=apps.user.utils.referal_code_generator, editable=False,
                                   max_length=100,
                                   unique=True),
        ),
```
6. And finally, change second migration to:
```python
def gen_referal_code(apps, schema_editor):
    User = apps.get_model('user', 'User')
    for row in User.objects.all():
        row.referal_code = utils.referal_code_generator()
        row.save(update_fields=['referal_code'])

class Migration(migrations.Migration):

    ....

    operations = [
        migrations.RunPython(gen_referal_code, reverse_code=migrations.RunPython.noop)
    ]
```
7. Run `migrate`.

After that our actions will be:
1. The first migration add `null` values to `referal_code`
2. The second migration fill existing rows unique values
3. The last migration add `unique=True` to our field.

**Thanks for reading**