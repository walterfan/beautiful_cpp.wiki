# 基本骨架

至少有一个 I/O Context, 代表着你的程序与操作系统的 I/O service 之间的连接

为完成 IO 操作，你的程序会需要一个 I/O Object, 例如 TCP Object

## 同步连接的时序

1. 调用 I/O Object 来初始化连接操作
2. I/O Object 转发请求到 I/O execution context
3. I/O execution context 调用操作系统来进行连接操作
4. 操作系统返回操作结果给 I/O execution context
5. I/O execution context 转换操作系统错误为 boost::system::error_code
6. I/O Object 抛出一个属于 boost::system::system_error 的异常

![](https://user-images.githubusercontent.com/260126/209961534-1c4a604f-a6e0-4a52-9afa-4e431ba1139e.png)


## 异步连接的时序

1. 调用 I/O Object 来初始化连接操作
2. I/O Object 转发请求到 I/O execution context
3. I/O execution context 给操作系统发信号来启动连接操作
4. 操作系统通过将结果放入队列来指示连接操作完成结果，准备给 I/O execution context 来获取
5. 当使用 io_context 作为 I/O execution context, 你的程序需要调用 `io_context::run()` 或它的其他类似的成员函数来获取想要的结果
如果有未完成的异步操作，调用 `io_context::run()` 会阻塞， 所有一旦你启动了你的第一个异步操作，通常就要调用 `io_context::run()`。
6. 在`io_context::run()` 调用中，I/O execution context 将结果从队列中取出，将其翻译为 error_code, 并传递给你的 completion handler

![](https://user-images.githubusercontent.com/260126/209961577-00076326-8db7-49e7-987d-fdc34683a7ce.png)

![](https://user-images.githubusercontent.com/260126/209961614-ea17a390-43ff-437a-b0a7-eb31fa85171b.png)

# 异步模式

# 核心概念和功能

# 组合和完成令牌

# 网络

# 计时器

# 文件

# 管道

# 信号处理