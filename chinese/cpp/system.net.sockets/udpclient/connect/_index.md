---
title: "System::Net::Sockets::UdpClient::Connect 方法"
linktitle: "Connect"
second_title: "Aspose.Font 适用于 C++"
description: "System::Net::Sockets::UdpClient::Connect 方法。建立到指定主机上指定端口的连接（C++）。"
type: docs
weight: 300
url: /zh/cpp/system.net.sockets/udpclient/connect/
---
## UdpClient::Connect(String, int32_t) method


在指定主机上建立到指定端口的连接。

```cpp
void System::Net::Sockets::UdpClient::Connect(String hostname, int32_t port)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机名 | 字符串 | 您打算连接的远程 DNS 主机的名称。 |
| 端口 | int32_t | 您打算进行通信的本地端口号。 |

## 另请参阅

* Class [String](../../../system/string/)
* Class [UdpClient](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
## UdpClient::Connect(System::SharedPtr\<IPAddress\>, int32_t) method


在指定端口上与指定地址的主机建立连接。

```cpp
void System::Net::Sockets::UdpClient::Connect(System::SharedPtr<IPAddress> addr, int32_t port)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| addr | System::SharedPtr\<IPAddress\> | 远程主机的 [IPAddress](../../../system.net/ipaddress/)，用于发送数据。 |
| 端口 | int32_t | 您打算进行通信的本地端口号。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPAddress](../../../system.net/ipaddress/)
* Class [UdpClient](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
## UdpClient::Connect(System::SharedPtr\<IPEndPoint\>) method


与远程端点建立连接。

```cpp
void System::Net::Sockets::UdpClient::Connect(System::SharedPtr<IPEndPoint> endPoint)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| endPoint | System::SharedPtr\<IPEndPoint\> | 您绑定 UDP 连接的端点。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPEndPoint](../../../system.net/ipendpoint/)
* Class [UdpClient](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
