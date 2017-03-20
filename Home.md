#wiki索引

##工具收藏 

###Package Tip: Use flake8 for checking code quality

###[python  unicode tutorial](http://farmdev.com/talks/unicode/)
###django query operators


    exact
    iexact
    contains
    icontainsingt
    gte
    lt
    lte
    startswith
    istartswith
    endswith
    iendswith
    range
    year
    month
    day
    week_day
    isnull
    search
    regex
    iregex


###python 文件操作
* [参考1](http://blog.csdn.net/scelong/article/details/6971917)
* [参考2](http://segmentfault.com/blog/caspar/1190000000414339)

###python 线程池


###[python学习——大文件分割与合并](http://www.cnblogs.com/shenghl/p/3946656.html)

###python 压缩/解压  ZipFile
* [参考1](http://blog.csdn.net/jgood/article/details/4351911)
* [参考2](http://www.cnblogs.com/qq78292959/archive/2013/03/27/2985310.html)打包，不压缩，需要参数）




###[采集百度地图](http://www.oschina.net/code/snippet_90475_9224)

###[python 模块学习](http://pymotw.com)

###[python zlib 分块](http://blog.csdn.net/jgood/article/details/4608546)

###[爬虫经验总结](http://blog.csdn.net/pzlsun/article/details/24997645)
###[python 在windows调用 rar](http://www.cnblogs.com/VincentHome/archive/2013/04/24/3041351.html)
###[vps 一键安装LNMP，配置wordpress](http://www.howsci.com/vps-and-wordpress.html)

    wget -c http://soft.vpser.net/lnmp/lnmp1.1-full.tar.gz && tar zxvf lnmp1.0-full.tar.gz && cd lnmp1.0-full && ./ubuntu.sh


###[python 并行化](http://segmentfault.com/blog/caspar/1190000000414339)

###wordpress 开启远程 xmlrcp插件
* [参考1](https://gist.github.com/Latz/3800468)
* [参考2](http://wpengineer.com/2484/xml-rpc-enabled-by-default-in-wordpress-3-5/)


###[在VPS 安装GUI 桌面程序，(ubuntu）]


    ===一下是xfce4==ubuntu的类似，看参考2===
    sudo apt-get update
    sudo apt-get install xfce4 -y
    sudo apt-get install tightvncserver
    vncserver #配置
    vncserver -kill :1 #
    sudo apt-get install nano
    nano ~/.vnc/xstartup
    startxfce4&

    sudo apt-get install firefox


* [参考1](http://techdigy.com/2013/06/03/install-a-desktop-environment-on-your-linux-vps-xfce4-ubuntu-11-10/)
* [参考2](https://my.vps6.net/knowledgebase/59/How-to-Install-VNC-wor-Ubuntu-Desktop-on-VPS.html)
* [参考3](http://crm.vpscheap.net/knowledgebase.php?action=displayarticle&id=28)(ubuntu)

###开启多个RDP
* [参考1](http://itbbs.pconline.com.cn/network/15380473.html)
* [参考2](http://blogs.technet.com/b/ptsblog/archive/2012/03/30/integrating-remote-desktop-services-with-sharepoint-server-2010.aspx)

###redis 安装，使用
* [参考](http://blog.fens.me/linux-redis-install/)

###[python 编码 解码 问题]
* [参考](http://blog.csdn.net/a657941877/article/details/9063883)

###[前端 框架 工具推荐]
* [参考](http://www.sitepoint.com/top-10-front-end-development-frameworks/)
* [参考](http://stylebootstrap.info/#body)
* [参考](http://www.layoutit.com/build#)
* [参考](http://bootsnipp.com)
* [参考](http://bootswatch.com)
* [参考](http://getfuelux.com)（这个是推荐学习）
* [参考](http://bootswatchr.com)
* [参考](https://github.com/addyosmani/backbone-fundamentals)(重点)

###压力测试和评测工具`Siege`

###AngularJS  CRUD（增加Create、查询Retrieve、更新Update、删除Delete）

###Repo for 'Learning JavaScript Design Patterns'

* https://github.com/addyosmani/critical
* http://gruntjs.com/
* https://github.com/addyosmani/grunt-uncss

###Yeoman 介绍安装

* http://yeomanjs.org/
* http://www.cnblogs.com/cocowool/archive/2013/03/09/2952003.html

###backbone 教程
* http://www.ibm.com/developerworks/cn/web/wa-backbonejs/

###grunt
* http://tgideas.qq.com/webplat/info/news_version3/804/808/811/m579/201307/216460.shtml

###AngularJS 学习资源
* http://www.zouyesheng.com/angular.html#toc1
* https://github.com/jmcunningham/AngularJS-Learning#books

###图书
* http://www.ebookee.net/

###前端资源
* 图标：http://glyphicons.com/

###数据库 持久化：sqlalchemy
* http://my.oschina.net/1123581321/blog/179333

###sqlalchemy中文问题解决方案
* http://firefish.blog.51cto.com/298258/112794

###SQLAlchemy属性


    nullable=False 不能为空
    primary_key=True 主键
    ForeignKey('province.id',ondelete='CASCADE',onupdate='CASCADE') 外键;同步更新
    unique 不重复写入
    Integer 整数
    String (size) 有最大长度的字符串
    Text 长 unicode 文本
    DateTime 表示为 datetime 对象 的时间和日期
    Float 存储浮点值
    Boolean 存储布尔值
    PickleType 存储一个持久化 Python 对象
    LargeBinary 存储任意大的二进制数据

* 参考：http://blog.csdn.net/qq435792305/article/details/8664671

###python 时间
* http://www.cnblogs.com/qq78292959/archive/2013/03/22/2975786.html

###调用外部命令


    import pip
    from subprocess import call
    for dist in pip.get_installed_distributions():
        call("pip install --upgrade " + dist.project_name, shell=True)


* 参考：http://stackoverflow.com/questions/2720014/upgrading-all-packages-with-pip

###python 时间操作
`import pytz`

###python 正则，网络爬虫
* http://www.cnblogs.com/huxi/archive/2010/07/04/1771073.html （正则）

###scrapy 文档
* 文档1：http://scrapyd.readthedocs.org/en/latest
* 文档2：http://doc.scrapy.org/en
* 各种教程;https://github.com/scrapy/scrapy/wiki
* 教程之一：http://bgrva.github.io/blog/2014/03/04/scrapy-after-tutorials-part-1/

###supervisor 在同个服务器上，避免冲突，每个网站配置 独立的 supervisor socket


    #/home/lotaku/workspace/owl/supervisord.conf
    [unix_http_server]
    file = /home/loe/owl/supervisor.sock


###web自动化测试，网页爬虫，JS自动执行、渲染

* 动态生成(前端JS后继运算加载)的页面
* phantomjs（非浏览器 JS执行）
* webkit (一种浏览器内核）
* Casperjs （phantomjs的更高级易用的封装，做自动化测试web应用）
* spynner（python的一个库，实现完整的浏览器功能，包括javascript交互，渲染，AJAX等，做爬虫的好帮手）
*     https://github.com/makinacorpus/spynner
* splinter，打开浏览器，自动操作。
* jeanphix/Ghost.py ：比spynner更好？https://github.com/jeanphix/Ghost.py
* jpython的JS爬虫框架（HtmlUnit) http://blog.databigbang.com/web-scraping-ajax-and-javascript-sites/ 
* selenium 模拟浏览器的真实操作，文档详细，功能强大，可以配合 pyvirtualdisplay（隐藏浏览器窗口）实现任何浏览器的操作。可以抓取动态网页。

注：性能更好的是，分析javascript的动作，在后端自己处理

###phantomjs安装
* ubuntu系统（非最新版本）：sudo apt-get install PhantomJS
* 安装最新版的教程：http://codecuriosity.com/blog/2013/01/30/install-phantomjs-on-ubuntu/

###数据库 排查死锁
`mysql> show engine innodb status\G`

###casperjs 和python 结合
* https://www.youtube.com/watch?v=DeUg3N7dkng&list=PLei96ZX_m9sVFBCU6PTyinHrT-4Sh0VWI

###selenium do not show browser

###selenium :Check if any alert exists using selenium with python
* http://stackoverflow.com/questions/19003003/check-if-any-alert-exists-using-selenium-with-python

###python Selenium 浏览器扩展
* Python Using Adblock with Selenium and Firefox Webdriver
* http://stackoverflow.com/questions/20832159/python-using-adblock-with-selenium-and-firefox-webdriver

###python-spynner-installation-in-ubuntu
* http://www.guguncube.com/2733/python-spynner-installation-in-ubuntu

###linux（64位）安装rar，并解压被压缩成多个rar的文件
unrar 也是一样，可以先下载包，直接安装
* 安装命令`sudo dpkg -i packege_name.deb`
* [64位 ubuntu rar deb包下载地址](http://mirrors.kernel.org/ubuntu/pool/multiverse/r/rar/rar_4.2.0-1_amd64.deb)
* [64位 ubuntu unrar deb包下载地址](http://mirrors.kernel.org/ubuntu/pool/multiverse/u/unrar-nonfree/unrar_5.0.10-1_amd64.deb)

* [参考](http://blog.csdn.net/qhwang0427/article/details/9699431)

###linux下分卷压缩，合并解压的3种方法
```python
#解压命令
unrar x test.part01.rar
#压缩命令
rar a  -m0 -v1m file_name

rar a -r -rr10 -s /media/data/homes-backup.rar @/path/to/home-list
-ep = Files are added to an archive without including the path information. Could result in multiple files existing in the archive with same name.
-ep1 = Do not store the path entered at the command line in archive. Exclude base folder from names.
-ep2 = Expand paths to full. Store full file paths (except drive letter and leading backslash) when archiving.

```
* https://wiki.archlinux.org/index.php/RAR#RAR
* http://blog.51yip.com/linux/988.html

###python 多线程
简言之，IO 密集型任务选择multiprocessing.dummy，CPU 密集型任务选择multiprocessing
* http://segmentfault.com/blog/caspar/1190000000414339

###python ftp 多线程 上传 （必须每个线程都登录一次）参考链接成功解决我的问题。
* http://stackoverflow.com/questions/2549829/using-ftplib-for-multithread-uploads

###python 学习指南
* http://docs.python-guide.org/en/latest/intro/learning/

###python GUI 界面 开发
* http://hutaow.com/blog/2013/12/16/using-pyqt-as-graphical-interface-for-python/

### PyQt
* [信号](http://www.linuxzen.com/pyqt4-xin-hao-he-cao-xiang-jie.html)

###将 Python 脚本转换为可执行程序
* http://hutaow.com/blog/2013/12/24/convert-python-script-to-executable-program/

###SQLAlchemy Polymorphic Relationship with Concrete Inheritance 类继承，抽象类
* http://stackoverflow.com/questions/9223630/sqlalchemy-polymorphic-relationship-with-concrete-inheritance
* (推荐）http://stackoverflow.com/questions/9606551/sqlalchemy-avoiding-multiple-inheritance-and-having-abstract-base-class 

###python logging
* http://outofmemory.cn/code-snippet/450/python-rizhi-logging-module-usage-summary

###搭建个人wiki gollum
* http://www.yangzhiping.com/tech/gollum.html

###图片下载
* http://stackoverflow.com/questions/13137817/how-to-download-image-using-requests


###百度云自动上传下载（github源码）
* http://www.freehao123.com/baiduyun-linux-vps/

###pip 重装包 命令
`pip install -I pillow`

###将 Python 脚本转换为可执行程序

安装 cx-freeze
`sudo apt-get install cx-freeze`

* [参考](http://hutaow.com/blog/2013/12/24/convert-python-script-to-executable-program/)
* [参考2](https://answers.launchpad.net/ubuntu/+source/cx-freeze/+question/240057)

### 解决cx_Freeze的import error 问题 import error: no module named atexit

main.py中加入“`import atexit`”就解决了

* [参考](http://lerry.me/post/2012/01/27/deal-with-import-error-of-cx_freeze)

###[开启Ubuntu的DNS本地缓存，提高解析速度](articles/ubuntu_dns_cache)


###[修改gem的安装源](articles/change_source_of_gem)

###Sqlalchemy: secondary relationship update 
遇到错误：Duplicate entry
* [参考](http://stackoverflow.com/questions/12787452/sqlalchemy-secondary-relationship-update/20834991#20834991)

###Multi-threaded use of SQLAlchemy 多线程 安全
* [参考](http://stackoverflow.com/questions/6297404/multi-threaded-use-of-sqlalchemy)
* [参考2](http://stackoverflow.com/questions/12787452/sqlalchemy-secondary-relationship-update/20834991#20834991)
* [参考3](https://bitbucket.org/zzzeek/sqlalchemy/wiki/UsageRecipes/UniqueObject)

###Python线程同步机制: Locks, RLocks, Semaphores, Conditions, Events和Queues
* [参考](http://yoyzhou.github.io/blog/2013/02/28/python-threads-synchronization-locks/)
* [Python模块学习: threading 多线程控制和处理](http://blog.csdn.net/jgood/article/details/4305604)
* [Python模块学习: thread 多线程处理](http://blog.csdn.net/JGood/article/details/4299476)
###django 时间 保存 不准确
* 中间件 ，信号

###一行 Python 实现并行化 -- 日常多线程操作的新思路
* [参考](http://segmentfault.com/blog/caspar/1190000000414339)

###Django/Python - Check a date is in current week
####[判断时间是在本周还是上周](articles/check_date_range)
* 待深入学习的优秀库:https://github.com/crsmithdev/arrow
* [参考](http://stackoverflow.com/questions/9159173/django-python-check-a-date-is-in-current-week)

###Index and Slice a Generator in Python

```python
import itertools
class Indexable(object):
    def __init__(self,it):
        self.it = iter(it)
    def __iter__(self):
        for elt in self.it:
            yield elt
    def __getitem__(self,index):
        try:
            return next(itertools.islice(self.it,index,index+1))
        except TypeError:
            return list(itertools.islice(self.it,index.start,index.stop,index.step))
```
* http://stackoverflow.com/questions/2322642/index-and-slice-a-generator-in-python

###SQLAlchemy 数据库迁移 ,使用  alembic
```python
#进入项目根目录，初始化
alembic init alembic
#修改数据库链接配置（项目目录下的alembic.ini)
sqlalchemy.url = driver://user:pass@localhost/dbname
#创建迁移版本
alembic revision -m "say anything..."
#编辑该迁移版本文件，在alembic/version/ 目录下
def upgrade():
    op.add_column('old_download_links', sa.Column('file_size_unit', sa.String(20)))
    op.add_column('new_download_links', sa.Column('file_size_unit', sa.String(20)))

def downgrade():
    op.drop_column('old_download_links', 'file_size_unit')
    op.drop_column('new_download_links', 'file_size_unit')
#执行迁移命令
alembic upgrade head
#更详细的操作看参考文档
```
* [参考](http://alembic.readthedocs.org/en/latest/)

###上传文件大小限制，常用表示
```python
# 2.5MB - 2621440
# 5MB - 5242880
# 10MB - 10485760
# 20MB - 20971520
# 50MB - 5242880
# 100MB 104857600
# 250MB - 214958080
# 500MB - 429916160
```

###python 执行外部 shell 命令
* [subprocess with timeout](http://stackoverflow.com/questions/1191374/subprocess-with-timeout)
* [Running shell command from python and capturing the output](http://stackoverflow.com/questions/4760215/running-shell-command-from-python-and-capturing-the-output)

### python 截图
####[django python 图片 截图代码](articles/image_jcrop)
####jpeg 无法截图
* [参考1](http://peterthelion.com/posts/freetype-jpeg-zlib-and-python-imaging-library-osx-10-5.html)
* [参考2](http://huangx.in/14/under-mac-osx-lion-pil-errors-broken-data-stream-resolution-jpeg-format-pictures-problem)


###[遍历所有文件夹，子文件夹，文件名，可以返回文件的绝对路径](articles/traverse_directory)
### 前端 CSS UI
* http://designmodo.github.io/Flat-UI/

###youtube-dl 
下载youtube视频，还有少量其他网站支持。python写的命令行工具
git上面7000多赞

* https://github.com/rg3/youtube-dl/

###pip 错误 
```python
#错误信息
ImportError: cannot import name IncompleteRead
#解决方法
sudo apt-get remove python-pip
wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
sudo python get-pip.py

```

* [参考](https://bugs.launchpad.net/ubuntu/+source/python-pip/+bug/1306991)

###sqlalchemy "Too many connections"

```python
#方法1，修改engine参数
from sqlalchemy.pool import NullPool
db = create_engine('mysql://root@localhost/test_database', poolclass=NullPool)
#修改mysql的最大链接数，看参考2
#查看最大连接数的值。
#mysqladmin -uusername -ppassword variables |find "max_con"

mysql -uusername -ppassword
set GLOBAL max_connections=300

```
* [参考](http://stackoverflow.com/questions/8645250/how-to-close-sqlalchemy-connection-in-mysql)
* [参考2](http://www.cnblogs.com/lan0725/archive/2008/09/03/1873945.html)


###How do I get "date.strftime" in the language set by "/i18n/setlang/"
```python
from django.utils.dateformat import format
format(value, format_string)
```
* [参考](https://groups.google.com/forum/#!topic/django-users/tLeNAbbMDnM)

###python requests post array
```python
def move_files_to_dir(self,files_list=[], to='fmaszx',):
    #done 文件夹 ：fmaszx
    #delete 文件夹：hwsukj
    data = {
        'to':to,#ftp 文件ID 197173
        'auth[]':[ file_id for file_id in files_list],
        }

    url = 'http://xxxx.net/api/file/move'
    try:
        r = self.r_session.post(url=url,data=data, allow_redirects=True)
        print r.text
    except Exception as e:
        raise e
```
* [参考](http://stackoverflow.com/questions/22974772/querystring-array-parameters-in-python-using-requests)

###内容管理系统
* plone

###php web frameworks
* laravel

###python itertools的使用
* [参考](http://blog.csdn.net/xiaocaiju/article/details/6968123)

###为什么选择ember js 和angular js 比较，以及学习资料
* [参考](http://www.iteye.com/news/28275)

###ubuntu 64 位 deb flash 插件 官方下载
* [下载页面](https://launchpad.net/ubuntu/+source/adobe-flashplugin/11.2.202.425-0precise1/+build/6631480)

### Installing PyQuery  : 'gcc' failed with exit status
```shell
sudo apt-get install gcc libxml2-dev libxslt1-dev python-dev
```

###ugettext and ugettext_lazy functions not recognized by makemessages in Python Django
* [参考](http://stackoverflow.com/questions/16509160/ugettext-and-ugettext-lazy-functions-not-recognized-by-makemessages-in-python-dj)


###Centos 问题集
####? 搜索包并下载 手动安装 
```shell
http://pkgs.org
#centos 源
http://dl.iuscommunity.org/pub/ius/stable/CentOS/6/x86_64/
```
###Mysql 问题集
####? 用户，权限相关
```shell
The create user command:
<!---->mysql> CREATE USER yy IDENTIFIED BY '123';

yy表示你要建立的用户名，后面的123表示密码

上面建立的用户可以在任何地方登陆。

如果要限制在固定地址登陆，比如localhost 登陆：


<!---->mysql> CREATE USER yy@localhost IDENTIFIED BY '123';


grant:
<!---->mysql> GRANT ALL PRIVILEGES ON *.* TO user;@localhost

 
<!---->grant select,insert,update,delete on *.* to test1@"%" Identified by "abc";

grant select,insert,update,delete on *.* to test1@"%" Identified by "abc";

格式：grant select on 数据库.* to 用户名@登录主机 identified by "密码"

 

 

修改密码：

 
<!---->mysql> grant   all   privileges   on   pureftpd.*   to   koko@localhost   identified   by   'mimi';  



flush:
<!---->mysql> flush privileges;

 

 

查看用户信息：
<!---->mysql> select host,user from mysql.user; 
```
####? 1130 host is not allowed to connect to this MySQL server
```shell
# 执行权限命令
GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'%' IDENTIFIED BY 'mypassword' WITH GRANT OPTION;
```
* [参考](http://till.iteye.com/blog/115659)

####? Lost connection to MySQL server at 'reading initial communication packet', system error: 0
```shell
#--> edited the my.cnf (found at /etc/mysql/my.cnf) removing the line bind-address=127.0.0.1
```
####? is not allowed to connect to this MySQL server
```shell
#-->
mysql -u root -p
Enter password: <enter password>
mysql>use dataentry
mysql>GRANT ALL ON *.* to root@'123.123.123.123' IDENTIFIED BY 'put-your-password';
mysql>FLUSH PRIVILEGES;
mysql>exit
```
####? No module named MySQLdb
```shell
#--> pip install mysql-python
```

####? EnvironmentError: mysql_config not found
```shell
#--> sudo apt-get install libmysqld-dev
```
###? 找到不到 pid文件
```shell
#--> 如果是使用lnmp安装，可以把默认的配置文件夹改名或者删除，执行下面的重启命令就可以了
./lnmp restart
```


### python 问题集
####? list 转换成 tuple 元素个数可以自定义
```
zip(*2*[iter(x)])
[(0, 1), (2, 3), (4, 5), (6, 7)]
```
####? python 后台运行 daemon
```python
# 安装包: pip install python-daemon
import daemon
import time

def do_something():
    while True:
        with open("/tmp/current_time.txt", "w") as f:
            f.write("The time is now " + time.ctime())
        time.sleep(5)

def run():
    with daemon.DaemonContext():
        do_something()

if __name__ == "__main__":
    run()
```
* [参考](http://stackoverflow.com/questions/4637420/efficient-python-daemon)



### wordpress 问题集
####? 用户名 密码 正确 连接数据库 失败
```shell
#--> host 换成127.0.0.1 或 localhost
```
####?> 安装插件
```shell
chown -R www /home/wwwroot/ #之后问题解决。
```
* [参考](http://ituibar.com/solve-the-vps-wordpress-backend-cannot-display-install-or-replace-the-new-theme/)

###SQLAlchemy 问题集
####? sqlalchemy.exc.OperationalError: (OperationalError) (2002, "Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)") None None
```shell
#--> DB_ENGINE = create_engine("mysql://username:password@localhost/dbname?charset=utf8&unix_socket=/run/mysqld/mysqld.sock", pool_size=300, max_overflow=1000,echo=True)
```

### linux 问题集
####? 根据 程序名 kill 程序
```shell
#--> kill $(ps aux | grep '[p]ython csp_build.py' | awk '{print $2}')
```
* [参考](http://stackoverflow.com/questions/3510673/find-and-kill-a-process-in-one-line-using-bash-and-regex)

####? 显示文件的大小 human size
```shell
#--> ls -lh
```

### PyQuery 问题集
```shell
left_boxes = h.find('div[id="strategy "]')
for left_box in left_boxes:
    print '*'*99
    print pq(left_box).html()
    print '*'*99
```



### linux 压缩解压 问题集
```shell
xz -z -->要压缩的tar后缀的文件
xz -d -->要解压的tar.xz后缀的文件


tar

-c: 建立压缩档案
-x：解压
-t：查看内容
-r：向压缩归档文件末尾追加文件
-u：更新原压缩包中的文件

这五个是独立的命令，压缩解压都要用到其中一个，可以和别的命令连用但只能用其中一个。下面的参数是根据需要在压缩或解压档案时可选的。

-z：有gzip属性的
-j：有bz2属性的
-Z：有compress属性的
-v：显示所有过程
-O：将文件解开到标准输出

下面的参数-f是必须的

-f: 使用档案名字，切记，这个参数是最后一个参数，后面只能接档案名。

# tar -cf all.tar *.jpg
这条命令是将所有.jpg的文件打成一个名为all.tar的包。-c是表示产生新的包，-f指定包的文件名。

# tar -rf all.tar *.gif
这条命令是将所有.gif的文件增加到all.tar的包里面去。-r是表示增加文件的意思。

# tar -uf all.tar logo.gif
这条命令是更新原来tar包all.tar中logo.gif文件，-u是表示更新文件的意思。

# tar -tf all.tar
这条命令是列出all.tar包中所有文件，-t是列出文件的意思

# tar -xf all.tar
这条命令是解出all.tar包中所有文件，-x是解开的意思 

压缩
tar –cvf jpg.tar *.jpg //将目录里所有jpg文件打包成tar.jpg
tar –czf jpg.tar.gz *.jpg   //将目录里所有jpg文件打包成jpg.tar后，并且将其用gzip压缩，生成一个gzip压缩过的包，命名为jpg.tar.gz
tar –cjf jpg.tar.bz2 *.jpg //将目录里所有jpg文件打包成jpg.tar后，并且将其用bzip2压缩，生成一个bzip2压缩过的包，命名为jpg.tar.bz2
tar –cZf jpg.tar.Z *.jpg   //将目录里所有jpg文件打包成jpg.tar后，并且将其用compress压缩，生成一个umcompress压缩过的包，命名为jpg.tar.Z
rar a jpg.rar *.jpg //rar格式的压缩，需要先下载rar for linux
zip jpg.zip *.jpg //zip格式的压缩，需要先下载zip for linux

解压
tar –xvf file.tar //解压 tar包
tar -xzvf file.tar.gz //解压tar.gz
tar -xjvf file.tar.bz2   //解压 tar.bz2
tar –xZvf file.tar.Z   //解压tar.Z
unrar e file.rar //解压rar
unzip file.zip //解压zip

总结
1、*.tar 用 tar –xvf 解压
2、*.gz 用 gzip -d或者gunzip 解压
3、*.tar.gz和*.tgz 用 tar –xzf 解压
4、*.bz2 用 bzip2 -d或者用bunzip2 解压
5、*.tar.bz2用tar –xjf 解压
6、*.Z 用 uncompress 解压
7、*.tar.Z 用tar –xZf 解压
8、*.rar 用 unrar e解压
9、*.zip 用 unzip 解压
```
[参考](http://www.cnblogs.com/siylz/articles/1674984.html)

### supervisor 问题集
```
#question: error: <class 'socket.error'>, [Errno 13] Permission denied
#answer:
sudo chown wwhf_fzz /tmp/supervisor.sock

# 在centos 上 配置 supervisor 和 python
https://rayed.com/wordpress/?p=1496

```
### Django 问题集
####? nginx 部署
```shell
question: 在centos 6 安装 nginx
#answer
su -c 'rpm -Uhv http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm' su -c 'yum install -y nginx'
参考：(答案来自博文的评论)
https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-centos-6-with-yum
#------------------
http://michal.karzynski.pl/blog/2013/06/09/django-nginx-gunicorn-virtualenv-supervisor/

# 建议用户组，新建用户，退出登录

```

####? template: with 语法：设置变量，连接变量名
```shell
{% with "page"|add:i as page %}
    {{ page | safe }}
{% endwith %}
```
####? queryset的各种用法
```python
','.join(users.values_list('name', flat=True)
```


####? form表单 取得选择项
```python
{% for choice_value, choice_name in contact_field_form.fields.field_type.choices %}
<option value="{{ choice_value }}">{{ choice_name }}</option>
{% endfor %}
```

####? 国际化
```python
#settings.py
LANGUAGE_CODE = 'zh-cn'
#翻译从数据库里获取的值（一般是固定的几种状态值，比如 start，end）
#新建一个html页面，专门用来添加 {% trans %}start{% endtrans %} 这类值
#实际使用
from django.utils.translation import ugettext as _
name = u'start'
trans_name = _(name)

```
####? 带网页标签，不转意的翻译
```
from django.utils.safestring import mark_safe
body = mark_safe(_("""
Hello!
</br>
You have requested a password reset for your HiveAll system account.
</br>
New password for: {username}</br></br> Password: {password}</br></br>
""")).format(username=username, password=password)

```

###Django signal
```python
import django.dispatch
# 注册一个signal
delete_done = django.dispatch.Signal(providing_args=['obj'])

# 接受到singal后，调用该方法
def update_module_settings(sender, request, **kwargs):
    "Set language for the current user"
    lang = getattr(settings, 'LANGUAGES_DEFAULT', 'zh-cn')
    if request.user.username:
        try:
            user = request.user.get_profile()
            conf = UserSetting.objects.filter(user=user, name = 'language')[0]
            lang = conf.value
        except IndexError:
            pass
        except AttributeError:
            pass
    translation.activate(lang)
    request.session['django_language'] = lang
#将signal和需要调用的方法绑定
signals.set_user_module_settings.connect(update_module_settings ,sender=User)

#发送signal，与该signal绑定的方法会执行
signals.set_user_module_settings.send(sender=User,request=request)

```
```shell
# Django 自带的 针对 models 的 signal
Model signals

        pre_init
        post_init
        pre_save
        post_save
        pre_delete
        post_delete
        class_prepared

Management signals

        post_syncdb

Request/response signals

        request_started
        request_finished
        got_request_exception

Test signals

        template_rendered

```

### 正则表达式 问题集
####? 匹配所有中文，数字，英文字母，下划线，长度范围在0～30
```shell
reg = r'^[a-zA-Z0-9_\u4e00-\u9fa5]{0,30}$'
```

### Django 表单字段校验 form field validat
```python
# 在forms.CharField 定义校验器
from django.core.validators import RegexValidator

my_default_errors = {
    'required': _('This field is required'),
    'invalid': _('Max length not more than 30'),
}
name_regex = [RegexValidator(ur'^[a-zA-Z0-9_\u4e00-\u9fa5]{0,30}$', _('Max length not more than 30'))]
name = forms.CharField(validators=name_regex, max_length=256, error_messages=my_default_errors,
                        widget=forms.TextInput(attrs={'size':'50'}))

#~ end

```
### pip 依赖问题
```
# 安装 lxml
#centos 6
yum install libxslt-devel
```

