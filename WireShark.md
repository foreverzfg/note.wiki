1、用tcpdump命令抓包时可以用“-s”参数达到相同效果。比如以下命令只抓eth0上每个包的前80字节，
并把结果存到/tmp/tcpdump.cap文件中。
[root@server_1 /]# tcpdump -i eth0 -s 80 -w /tmp/tcpdump.cap

2、抓与指定机器的包
用tcpdump命令抓包时，也可以用“host”参数达到相同效果。比如以下命令只抓与10.32.200.131通信的包，并把结果存到/tmp/tcpdump.cap
文件中。
[root@server_1 /]# tcpdump-i eth0 host 10.32.200.131-w /tmp/tcpdump.cap
注意：设置Capture Filter之前务必三思，以免把有用的包也过滤掉，尤其是容易被忽略的广播包。当然有时候再怎么考虑也会失算，比如我有
一次把对方的IP地址设为filter，结果一个包都没抓到。最后只能去掉filter再抓，才发现是NAT（网络地址转换）设备把对方的IP地址改掉了。

3、WireShark过滤时，并用的是 && ，等于用 “==” 或 “eq”表示, 或者用 “||”表示，不指过滤IP信息，还可以过滤协议
ip.addr eq 10.116.32.163 && tcp.port == 10735 && http



