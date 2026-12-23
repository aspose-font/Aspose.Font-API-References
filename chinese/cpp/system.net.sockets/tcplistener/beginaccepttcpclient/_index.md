---
title: "System::Net::Sockets::TcpListener::BeginAcceptTcpClient 方法"
linktitle: "BeginAcceptTcpClient"
second_title: "Aspose.Font 适用于 C++"
description: "System::Net::Sockets::TcpListener::BeginAcceptTcpClient 方法。在 C++ 中启动异步接受操作。"
type: docs
weight: 600
url: /zh/cpp/system.net.sockets/tcplistener/beginaccepttcpclient/
---
## TcpListener::BeginAcceptTcpClient method


启动异步接受操作。

```cpp
System::SharedPtr<IAsyncResult> System::Net::Sockets::TcpListener::BeginAcceptTcpClient(AsyncCallback callback, System::SharedPtr<Object> state)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | AsyncCallback | 操作完成时将被调用的回调函数。 |
| state | System::SharedPtr\<Object\> | 用户提供的数据，用于唯一标识每个异步连接操作。 |

### ReturnValue

一个表示已启动的异步接受操作的 [IAsyncResult](../../../system/iasyncresult/) 对象。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [TcpListener](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
