# DNS 域名解析

将域名解析为 IP 地址，流程如下图所示：

![dns 解析](https://cdn.jsdelivr.net/npm/figure-bed@0.0.47/images/640.jpeg)

存在的优化点：
- 将资源全部挂载到同一个域名下，减少 dns 解析次数
- 使用 `dns-prefetch` 进行预解析

# 建立 TCP 连接

三次握手

存在的优化点：
- http2 多路复用

# 发送 http 请求，服务器处理请求，返回响应

存在的优化点：
- http 缓存

# 关闭连接

四次挥手

# 浏览器渲染

流程如下图所示：

![浏览器渲染](https://cdn.jsdelivr.net/npm/figure-bed@0.0.48/images/640.png)

存在的优化点：
- 懒加载

