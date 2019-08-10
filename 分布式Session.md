1、服务器内部的Session复制（网络问题）
2、数据库（并发量小）
3、Mencached（并发量高，但有问题）
4、Redis（基于内存，并发量虽比不上Mecached，但可靠性高）

登录后服务器生成Session，保存在Redis中，操作时从Redis中获取Session