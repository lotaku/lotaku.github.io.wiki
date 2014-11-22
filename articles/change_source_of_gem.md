###修改gem的安装源
####操作步骤：

1. 查看源，并删除

```python
gem sources --remove http://rubygems.org/
gem sources -l
```

2. 添加淘宝gem源

```conf
gem sources -a https://ruby.taobao.org/
```

* [参考](http://www.lirui.name/post/204.html)

