### django python 图片 截图
```python
# -*- coding: utf-8 -*-
import time
from cStringIO import StringIO
from hashlib import md5

from django import forms
from django.core.files.storage import default_storage
from django.core.files.uploadedfile import SimpleUploadedFile
from django.utils.encoding import smart_str


try:
    from PIL import Image
    print "have pil------------------------"
except ImportError:
    print "not pil------------------------"
    import Image


class JcropSelectForm(forms.Form):
    '''form表单头像的坐标'''
    # TODO: assert 0 < factor <= 1

    x = forms.FloatField()
    y = forms.FloatField()
    width = forms.FloatField()
    height = forms.FloatField()
    factor = forms.FloatField()
    pic = forms.CharField(required=False)

    def get_crop_box(self):
        cleaned_data = self.cleaned_data

        x = cleaned_data['x']
        y = cleaned_data['y']
        width = cleaned_data['width']
        height = cleaned_data['height']
        factor = cleaned_data['factor']

        nx = int(x / factor)
        ny = int(y / factor)
        nw = int(width / factor)
        nh = int(height / factor)
        return nx, ny, nx + nw, ny + nh

    def jcrop_image(self, size=None, image=None):
        if self.is_valid():
            if image is None:
                upload_to = 'orig/'
                try:
                    full_path = '%s%s' % (upload_to, self.cleaned_data['pic'])
                    image = default_storage.open(full_path)
                except Exception, e:
                    print 'file not found %s' % str(e)
                    return

            crop_box = self.get_crop_box()
            try:
                return crop_resize_image(image, crop_box, size)
            except Exception, e:
                print 'crop resize error %s' % str(e)
                return

        print self.errors


def crop_resize_image(file, box=None, size=None):
    im = Image.open(file)

    format = im.format

    if box is not None:
        im = im.crop(box)
    if size is not None:
        im = im.resize(size, Image.ANTIALIAS)

    buf = StringIO()
    im.save(buf, format)

    return SimpleUploadedFile(file.name, buf.getvalue())


def jcrop_image(jcrop_data, size=None, image=None):
    form = JcropSelectForm(data=jcrop_data)
    return form.jcrop_image(size, image)


def jcrop_save_orig_image(file, upload_to=None):
    if upload_to is None:
        upload_to = 'orig/'

    fname = file.name
    if '.' in fname:
        ext = '.' + file.name.split('.')[-1]
    else:
        ext = ''
    string = smart_str(u'%s:%d' % (fname, int(time.time())))
    hashed = md5(string)
    relate_path = '%s%s%s' % (upload_to, hashed.hexdigest()[:16], ext)

    fname = default_storage.save(relate_path, file)
    return {
        'fname': fname.replace(upload_to, '', 1),
        'url': default_storage.url(fname)
    }
```

