---
title: "System::Net::Sockets::IOControlCode 枚举"
linktitle: "IOControlCode"
second_title: "Aspose.Font 适用于 C++"
description: "System::Net::Sockets::IOControlCode 枚举。枚举 C++ 中的 IO 控制代码。"
type: docs
weight: 900
url: /zh/cpp/system.net.sockets/iocontrolcode/
---
## IOControlCode enum


枚举 [IO](../../system.io/) 控制代码。

```cpp
enum class IOControlCode : int64_t
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| AsyncIO | -2147195267 | 启用或禁用套接字的异步 I/O 模式。 |
| NonBlockingIO | -2147195266 | 将套接字标记为非阻塞。 |
| DataToRead | 1074030207 | 返回可供读取的字节数。 |
| OobDataRead | 1074033415 | 返回关于等待接收的带外数据的信息。 |
| AssociateHandle | -2013265919 | 将此套接字与伴随接口的指定句柄关联。 |
| EnableCircularQueuing | 671088642 | 当传入消息队列已满时，用新的传入数据报替换最早排队的数据报。 |
| Flush | 671088644 | 丢弃与此套接字关联的发送队列的当前内容。 |
| GetBroadcastAddress | 1207959557 | 返回一个 SOCKADDR 结构，其中包含当前套接字地址族的广播地址。 |
| GetExtensionFunctionPointer | -939524090 | 检索指向关联服务提供程序支持的指定扩展函数的指针。 |
| GetQos | -939524089 | 检索与套接字关联的 QOS 结构。 |
| GetGroupQos | -939524088 | 返回套接字组的 QOS 属性。 |
| MultipointLoopback | -2013265911 | 控制在多播会话中，由本地计算机上的应用程序发送的数据（不一定由同一 socket）是否会被加入到回环接口上多播目标组的 socket 接收。 |
| MulticastScope | -2013265910 | 控制路由器转发多播数据包的次数，也称为 TTL（生存时间）或跳数。 |
| SetQos | -2013265909 | 为 socket 设置 QOS 属性。 |
| SetGroupQos | -2013265908 | 为 socket 组设置 QOS 属性。 |
| TranslateHandle | -939524083 | 返回在伴随接口上下文中对 socket 有效的句柄。 |
| RoutingInterfaceQuery | -939524076 | 返回可用于连接指定远程地址的接口地址。 |
| RoutingInterfaceChange | -2013265899 | 启用在用于访问远程端点的本地接口更改时接收通知。 |
| AddressListQuery | 1207959574 | 返回 socket 可绑定的本地接口列表。 |
| AddressListChange | 671088663 | 启用在 socket 的协议族本地接口列表更改时接收通知。 |
| QueryTargetPnpHandle | 1207959576 | 检索底层提供程序的 SOCKET 句柄。 |
| NamespaceChange | -2013265895 | 控制当命名空间查询失效时套接字是否接收通知。 |
| AddressListSort | -939524071 | 对 IPv6 和 IPv4 目标地址列表进行排序，以确定用于建立连接的最佳可用地址。 |
| ReceiveAll | -1744830463 | 启用在网络上接收所有 IPv4 数据包。 |
| ReceiveAllMulticast | -1744830462 | 启用在网络上接收所有多播 IPv4 数据包。 |
| ReceiveAllIgmpMulticast | -1744830461 | 启用在网络上接收所有 IGMP 数据包。 |
| KeepAliveValues | -1744830460 | 控制发送 TCP 保活数据包以及发送间隔。 |
| AbsorbRouterAlert | -1744830459 | 此值等于 Winsock 2 'SIO_ABSORB_RTRALERT' 常量。 |
| UnicastInterface | -1744830458 | 设置用于发送单播数据包的接口。 |
| LimitBroadcasts | -1744830457 | 此值等于 Winsock 2 'SIO_LIMIT_BROADCASTS' 常量。 |
| BindToInterface | -1744830456 | 将套接字绑定到指定的接口索引。 |
| MulticastInterface | -1744830455 | 设置用于发送多播数据包的接口。 |
| AddMulticastGroupOnInterface | -1744830454 | 使用通过索引标识的接口加入多播组。 |
| DeleteMulticastGroupFromInterface | -1744830453 | 将套接字从多播组中移除。 |

## 另请参阅

* Namespace [System::Net::Sockets](../)
* Library [Aspose.Font for C++](../../)
