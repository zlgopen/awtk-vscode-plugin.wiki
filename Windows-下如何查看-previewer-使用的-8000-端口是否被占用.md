1.在命令行下，看看有没有谁占用8000 端口：

```
netstat -ano | findstr LISTENING | findstr 8000
```

2.在任务管理器中看看有没有启动 httpd 服务(Incredibuild可能启动该服务)
