---
title: "System::Net::NetworkCredential::GetCredential 方法"
linktitle: "GetCredential"
second_title: "Aspose.Font 适用于 C++"
description: "System::Net::NetworkCredential::GetCredential 方法。返回 C++ 中指定主机名、端口和身份验证类型的凭据。"
type: docs
weight: 500
url: /zh/cpp/system.net/networkcredential/getcredential/
---
## NetworkCredential::GetCredential(String, int32_t, String) method


返回指定主机名、端口和身份验证类型的凭据。

```cpp
System::SharedPtr<NetworkCredential> System::Net::NetworkCredential::GetCredential(String host, int32_t port, String authenticationType) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | 字符串 | 主机名。 |
| 端口 | int32_t | 端口号。 |
| authenticationType | 字符串 | 身份验证类型。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [NetworkCredential](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
## NetworkCredential::GetCredential(System::SharedPtr\<Uri\>, String) method


返回指定 URI 和身份验证类型的凭据。

```cpp
System::SharedPtr<NetworkCredential> System::Net::NetworkCredential::GetCredential(System::SharedPtr<Uri> uri, String authenticationType) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | System::SharedPtr\<Uri\> | URI。 |
| authenticationType | 字符串 | 身份验证类型。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [NetworkCredential](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
