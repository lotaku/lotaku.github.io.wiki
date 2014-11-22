###[开启Ubuntu的DNS本地缓存，提高解析速度](articles/ubuntu_dns_cache)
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
    nameserver 233.5.5.5
    nameserver 233.6.6.6
    ```
4. sudo /etc/init.d/dnsmasq restart


* [参考](http://www.lirui.name/post/204.html)

