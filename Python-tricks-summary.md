### 2.1 Assertitions

* Use `assert` only for debug
* `assert` may simple switch on/off

### 2.2 Complacent Comma Placement
```python
bad:
names = ['Alex', 'Bob', 'Anna']

good:
names = ['Alex',
         'Bob',
         'Anna',] # comma also important
```

### 2.3 Context Manager
Use `with` instead try...finally. `With` automatically close the file
```python
with open('file.txt', 'w') as file:
    file.write('hello')
```
#### Supporting with in Your Own Objects 
```python
class FileManager:
    def __init__(self, filename):
         self.filename = filename

    def __enter__(self)
         self.file = open(self.filename, 'w')
         return self.file

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.file:
            self.file.close()

And now may use as:

with FileManager("hello.txt") as file:
    file.write("some text")
```

