### Django **how to** save file manually from any source to **FileField**

I worked many times with incoming files from user.
* User send one or many files used by rest api (_multipart/form-data_)
* User send form with files
* Get image from remote URL, download and save to ImageField

Finally, I wrote this short tutorial.

1. If you send files used by API/Form (__multipart/form-data__): request.FILES content your files
2. Django has `FILE_UPLOAD_HANDLERS` in settings.py:
```python
[
    'django.core.files.uploadhandler.MemoryFileUploadHandler',
    'django.core.files.uploadhandler.TemporaryFileUploadHandler',
]
```
3. Together **MemoryFileUploadHandler** and **TemporaryFileUploadHandler** provide Django’s default file upload behavior of reading small files into memory and large ones onto disk.
4. By default, if an uploaded file is smaller than 2.5 megabytes, Django will hold the entire contents of the upload in memory.
5. When you got a file, check it extension (for example, you want only png/jpeg)
6. Finally, if all ok, you may to save file in `DjangoModelWithFileField`. You may simple send `UploadedFile` to `FileField` and run `save`
```python
# files - list of UploadedFile
for file in files:
    CommentFile.objects.create(comment=comment, file=file)
```
And that's it! Django save you `MemoryFileUploadHandler` or `TemporaryFileUploadHandler` to you real file with `upload_to` path.

