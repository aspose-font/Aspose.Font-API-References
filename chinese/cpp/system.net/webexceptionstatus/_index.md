---
title: "System::Net::WebExceptionStatus 枚举"
linktitle: "WebExceptionStatus"
second_title: "Aspose.Font 适用于 C++"
description: "System::Net::WebExceptionStatus 枚举。枚举 C++ 中 WebException 类的状态码。"
type: docs
weight: 5000
url: /zh/cpp/system.net/webexceptionstatus/
---
## WebExceptionStatus enum


枚举 [WebException](../webexception/) 类的状态码。

```cpp
enum class WebExceptionStatus
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| 成功 | 0 | 未发生错误。 |
| NameResolutionFailure | 1 | 名称解析服务无法解析主机名。 |
| ConnectFailure | 2 | 无法在传输层联系远程服务点。 |
| ReceiveFailure | 3 | 未从远程服务器收到完整的响应。 |
| SendFailure | 4 | 未能将完整的请求发送到远程服务器。 |
| PipelineFailure | 5 | 该请求是流水线请求，但在收到响应之前连接已关闭。 |
| RequestCanceled | 6 | 请求已被取消或发生了无法分类的错误。 |
| ProtocolError | 7 | 从服务器收到的响应完整，但指示了协议级错误。 |
| ConnectionClosed | 8 | 连接被提前关闭。 |
| TrustFailure | 9 | 服务器证书无法验证。 |
| SecureChannelFailure | 10 | 使用 SSL 建立连接时发生错误。 |
| ServerProtocolViolation | 11 | 服务器响应不是有效的 HTTP 响应。 |
| KeepAliveFailure | 12 | 对指定 'Keep-Alive' 头的请求的连接意外关闭。 |
| Pending | 13 | 内部异步请求正在等待。 |
| 超时 | 14 | 在请求的超时时间内未收到响应。 |
| ProxyNameResolutionFailure | 15 | 名称解析服务无法解析代理主机名。 |
| UnknownError | 16 | 发生了未知类型的异常。 |
| MessageLengthLimitExceeded | 17 | 收到了一条超过指定限制的消息。 |
| CacheEntryNotFound | 18 | 未找到指定的缓存条目。 |
| RequestProhibitedByCachePolicy | 19 | 请求未被缓存策略允许。 |
| RequestProhibitedByProxy | 20 | 此请求未被代理允许。 |

## 另请参阅

* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
