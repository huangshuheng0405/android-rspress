# Windows

查找PID

假设查询端口号为8080的进程

```bash
netstat -ano | findstr :8080
```

在输出的信息中，找到`LISTENING`状态行最右侧的数字，那就是占用端口的**PID**

执行强制结束命令：

```bash
taskkill /F /PID 1234
```

> `/F`参数表示强制终止
