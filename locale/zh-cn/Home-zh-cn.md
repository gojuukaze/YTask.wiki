# YTask
YTask 是一个golang异步任务/队列 框架  


# 安装
```bash
go get -u github.com/gojuukaze/YTask/v3
```

# 特点
- 简单无侵入  
- 方便扩展broker，backend
- 支持所有能被序列化为json的类型（如：int，float，数组，结构体，复杂的结构体嵌套等）
- 支持任务重试，延时任务