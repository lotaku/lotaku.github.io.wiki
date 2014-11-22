###操作步骤：

1. sudo apt-get install dnsmasq
2. sudo gedit /etc/dhcp/dhclient.conf `在里面找到#prepend domain-name-servers 127.0.0.1;，去掉注释符号“#”。`
3. sudo gedit /etc/resolv.conf `在里面添加一行： nameserver 127.0.0.1。并且可以添加两个其他的DNS服务器。`
    <code>
    Google DNS 8.8.8.8 和 8.8.4.4
    OpenDNS 208.67.222.222 和 208.67.220.220
    Comodo DNS 156.154.70.22 和 156.154.71.22
    </code>
4. sudo /etc/init.d/dnsmasq restart


* [参考](http://www.lirui.name/post/204.html)

