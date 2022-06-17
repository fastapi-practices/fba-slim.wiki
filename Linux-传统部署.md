# Linux-传统部署
本文档以 Centos8 和全局 python 环境为例

## 1. Warning
由于 linux 中 python 版本问题, 需特别注意使用的 python 版本, 本仓库依据 python3.8, 未测试其他版本, 在 linux 系统中, 输入 `python -V`, 查看 python 版本号; 同时注意 pip 的坑, 输入 `pip -V`, 查看 pip 版本号及路径, 你需要提前做好这些准备, 以避免不必要的 python 环境问题（以全局环境为例，非虚拟环境）

1) 安装 python3.8（如果环境中没有，可以使用 `whereis python` 命令查看）
2) 设置 python3.8 为默认 python 环境
```shell
rm /usr/bin/python
ln -s /usr/bin/python3.8 /usr/bin/python
```
3) 设置 pip 默认为 python3.8 的
```shell
rm /usr/bin/pip
ln -s /usr/bin/pip3.8 /usr/bin/pip
```
> 这样直接使用 python, pip 默认就是 python3.8 环境了

## 2. 安装依赖
```shell
pip install -r requirements.txt
```

## 3. 安装 mysql8
参考链接: [centos8](https://cloud.tencent.com/developer/article/1855767)

Ps: 记得创建数据库(编码为utf8mb4)

## 4. 安装 redis
```shell
yum install redis -y
```

启动:
```shell
systemctl start redis
```

查看状态:
```shell
systemctl status redis
```

设置开机启动:
```shell
systemctl enable redis
```

## 5. 配置数据库，执行迁移
```text
1 > 修改 core/conf.py 文件中数据库配置: # DB, # redis ...

2 > 终端进入 backend/app/ 目录下, 生成迁移文件
    执行: alembic revision --autogenerate

3 > 执行迁移: alembic upgrade head

4 > 运行 init_test_data.py 文件，初始化数据
```

## 6. 安装 Gunicorn
```shell
pip install gunicorn uvloop httptools
```

编写 gunicorn 脚本(项目 app 路径下):
```shell
cd /root/fastapi_mysql_demo/backend/app
vi gunicorn.conf.py
```

文件内容
```python
# 监听内网端口
bind = '127.0.0.1:8001'

# 工作目录
chdir = '/root/fastapi_mysql_demo/backend/app'

# 并行工作进程数
workers = 1

# 指定每个工作者的线程数
threads = 2

# 监听队列
backlog = 512

# 超时时间
timeout = 120

# 设置守护进程,将进程交给 supervisor 管理；如果设置为 True 时，supervisor 启动日志为：
# gave up: fastapi_server entered FATAL state, too many start retries too quickly
# 则需要将此改为: False
daemon = True

# 工作模式协程
worker_class = 'uvicorn.workers.UvicornWorker'

# 设置最大并发量
worker_connections = 2000

# 设置进程文件目录
pidfile = '/root/fastapi_mysql_demo/backend/app/gunicorn.pid'

# 设置访问日志和错误信息日志路径
accesslog = '/var/log/fastapi_server/gunicorn_access.log'
errorlog = '/var/log/fastapi_server/gunicorn_error.log'

#设置这个值为true 才会把打印信息记录到错误日志里
capture_output = True

# 设置日志记录水平
loglevel = 'debug'

# python程序
pythonpath = '/usr/local/lib/python3.8/site-packages'

#启动 gunicorn -c gunicorn.conf.py main:app
```

创建日志文件夹:
```shell
mkdir /var/log/fastapi_server
```

## 7. 安装 Nginx
```shell
yum install epel-release -y
yum install nginx -y
```

启动:
```shell
systemctl start nginx
```

查看状态:
```shell
systemctl status nginx
```

设置开机启动:
```shell
systemctl enable nginx
```

配置: nginx 配置不太好讲明白, 建议百度，此处以 http 举例
```shell
server {
    listen       80 default_server;
    listen       [::]:80 default_server;
    server_name  服务器地址;

    root    /root/fastapi_mysql_demo;

    client_max_body_size   10m; #最大上传文件

    location / {
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_pass http://127.0.0.1:8001; # gunicorn绑定的端口号
            proxy_connect_timeout 300s;
            proxy_send_timeout 300s;    
            proxy_read_timeout 300s;
    }

    location /static {
                alias /root/fastapi_mysql_demo/backend/app/static;
}
```

## 8. 安装 supervisor
```shell
yum install supervisor -y
```

启动:
```shell
systemctl start supervisord
```

查看状态:
```shell
systemctl status supervisord
```

设置开机启动:
```shell
systemctl enable supervisord
```

创建 gunicorn 启动脚本:
```shell
cd /etc/supervisord.d
vi fastapi_server.conf
```

文件内容:
```text
[program:fastapi_server]
directory=/root/fastapi_mysql_demo/backend/app/
command=/usr/local/bin/gunicorn -c gunicorn.conf.py main:app
user=root
autostart=false
autorestart=true
startretries=5
redirect_stderr=true
stdout_logfile=/var/log/supervisor/fastapi_server.log
```

supervisorctl 管理命令:
```shell
# 查看进程
supervisorctl

# 重载
supervisorctl reload

# 查看所有进程的状态
supervisorctl status

# 停止服务
supervisorctl stop fastapi_server

# 启动服务
supervisorctl start fastapi_server

# 重启服务
supervisorctl restart fastapi_server

# 配置文件修改后可以使用该命令加载新的配置
supervisorctl update
```














