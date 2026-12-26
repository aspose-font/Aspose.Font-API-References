---
title: "System::Net::Sockets::TcpClient::Connect метод"
linktitle: "Connect"
second_title: "Aspose.Font для C++"
description: "System::Net::Sockets::TcpClient::Connect метод. Устанавливает соединение с указанным удалённым хостом в C++."
type: docs
weight: 500
url: /ru/cpp/system.net.sockets/tcpclient/connect/
---
## TcpClient::Connect(String, int32_t) method


Устанавливает соединение с указанным удалённым узлом.

```cpp
void System::Net::Sockets::TcpClient::Connect(String hostname, int32_t port)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| имя хоста | Строка | Удалённое имя хоста для подключения. |
| порт | int32_t | Порт удалённого хоста для подключения. |

## См. также

* Class [String](../../../system/string/)
* Class [TcpClient](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
## TcpClient::Connect(System::ArrayPtr\<System::SharedPtr\<IPAddress\>\>, int32_t) method


Устанавливает соединение с указанным удалённым узлом.

```cpp
void System::Net::Sockets::TcpClient::Connect(System::ArrayPtr<System::SharedPtr<IPAddress>> ipAddresses, int32_t port)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| ip-адреса | System::ArrayPtr\<System::SharedPtr\<IPAddress\>\> | IP‑адреса удалённого хоста. |
| порт | int32_t | Порт удалённого хоста для подключения. |

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPAddress](../../../system.net/ipaddress/)
* Class [TcpClient](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
## TcpClient::Connect(System::SharedPtr\<IPAddress\>, int32_t) method


Устанавливает соединение с указанным удалённым узлом.

```cpp
void System::Net::Sockets::TcpClient::Connect(System::SharedPtr<IPAddress> address, int32_t port)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| address | System::SharedPtr\<IPAddress\> | IP‑адрес удалённого хоста. |
| порт | int32_t | Порт удалённого хоста для подключения. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPAddress](../../../system.net/ipaddress/)
* Class [TcpClient](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
## TcpClient::Connect(System::SharedPtr\<IPEndPoint\>) method


Устанавливает соединение с указанным удалённым узлом.

```cpp
void System::Net::Sockets::TcpClient::Connect(System::SharedPtr<IPEndPoint> remoteEP)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| remoteEP | System::SharedPtr\<IPEndPoint\> | Удалённый хост для подключения. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPEndPoint](../../../system.net/ipendpoint/)
* Class [TcpClient](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
