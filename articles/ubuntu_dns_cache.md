###开启Ubuntu的DNS本地缓存，提高解析速度
####操作步骤：

1. sudo apt-get install dnsmasq
2. sudo gedit /etc/dhcp/dhclient.conf
    ```python
    #在里面找到#prepend domain-name-servers 127.0.0.1;，去掉注释符号“#”
    ```
3. sudo gedit /etc/resolv.conf
    ```conf
    #在里面添加一行： nameserver 127.0.0.1。并且可以添加两个其他的DNS服务器
    nameserver 8.8.8.8
    nameserver 8.8.4.4
    nameserver 223.5.5.5
    nameserver 223.6.6.6
    ```
4. sudo /etc/init.d/dnsmasq restart

5. 打开网络设置，点击IPV4设置，`方法`选择 `自动（DHCP）仅IP地址`，并在下方的DNS填上 `223.5.5.5`等好用DNS解析

* [参考](http://www.lirui.name/post/204.html)

