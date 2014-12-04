---
```python
BASE_PATH = os.path.dirname(os.path.abspath(__file__))
```
---
```python
int('554A',16)
```
---
```python
find . -name "*.pyc" -exec rm -rf {} \;
#or
find . -name '*.pyc' -delete
```
---
```python
#django form表单的 content字段的 错误信息text显示方法
{{ form.content.errors.as_text() }}
```
---
```python
#django 表单 验证：限制上传文件的类型和大小
def clean_content(self):
    content = self.cleaned_data['content']
    content_type = content.content_type.split('/')[0].lower()
    if len(content.name.split('.')) == 1:
        raise ValidationError(_('File type is not supported'))
    if content_type in UPLOAD_FILE_TYPES:
        if content._size > UPLOAD_FILE_MAX_SIZE:
            Msg = _('Please keep filesize under ')
            Msg += str(filesizeformat(UPLOAD_FILE_MAX_SIZE)) +'.'
            Msg += _('Current filesize ') + str(filesizeformat(content._size)) + '.'
            raise ValidationError(Msg)
    else:
        raise ValidationError(_('File type is not supported'))
    return content
```
---
```python
#humanize 可以将文件大小，时间，浮点数，大整数直接转成友好的阅读格式
```
---
```python
any(odl_inst.file_name == url_inst.file_name for url_inst in DOWNLOADING_LIST)
```
---
```python
django.utils.encoding.smart_unicode
django.utils.encoding.smart_str
```
---
```python
#python 字符串格式化
'{name},{age}'.format(age=18,name='kzc')
```
---
```python
#django 返回json数据
#data 是一个字典
def render_json(data):
    return HttpResponse(json.dumps(data, ensure_ascii=False))
```
---
