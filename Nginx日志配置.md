# 日志类型
Nginx主要包括两种类型的日志，如下所示：
* error.log
* access_log
error.log主要记录了Nginx对http请求的错误状态，以及Nginx本身服务的错误运行的状态。

access_log主要记录了Nginx的Http请求的访问状态（可以用于分析请求，客户的行为分析等）。

Nginx实现日志的打印主要是利用了一个名为log_format的配置。配置语法如下：

![](https://github.com/DarkblueTang/Nginx_quick_start/blob/master/images/25.jpg)

log_format只能配置在http下面。

# Log配置案例1
输入命令：
```
vim /etc/nginx/nginx.conf
```
输出如下：
![](https://github.com/DarkblueTang/Nginx_quick_start/blob/master/images/26.jpg)

输入如下命令：
```
tail /var/log/nginx/error.log
```
可以查看当前报错日志：

![](https://github.com/DarkblueTang/Nginx_quick_start/blob/master/images/27.jpg)

如果想要验证的话，可以先删除这个文件，然后重启服务。
然后请求一个会导致404页面的链接，然后查看这个文件就可以发现多处一条新的记录。

重启服务的命令如下：
```
systemctl restart nginx.service
或者：
systemctl stop nginx.service
systemctl start nginx.service
```
# Log配置案例2
输入命令：
```
vim /etc/nginx/nginx.conf
```
输出如下：

![](https://github.com/DarkblueTang/Nginx_quick_start/blob/master/images/28.jpg)

输入命令：
```
tail /var/log/nginx/access.log
```
即可看到用户请求的日志：

![](https://github.com/DarkblueTang/Nginx_quick_start/blob/master/images/29.jpg)





