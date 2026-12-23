---
title: "System::Text::EncodingProvider::GetEncoding 方法"
linktitle: "GetEncoding"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::EncodingProvider::GetEncoding 方法。获取 C++ 中与指定名称关联的编码。"
type: docs
weight: 100
url: /zh/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


获取与指定名称关联的编码。

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | const String\& | 要检索的编码名称。 |

### ReturnValue

一个指向与指定名称关联的 [Encoding](../../encoding/) 对象的共享指针，如果此提供程序不支持该编码，则为 nullptr。
## 备注



此方法旨在在派生类中被重写。

## 另请参阅

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


获取与指定代码页标识符关联的编码。

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 代码页 | int | 要检索的编码的代码页标识符。 |

### ReturnValue

一个指向与指定代码页关联的 [Encoding](../../encoding/) 对象的共享指针，如果此提供程序不支持该编码，则为 nullptr。
## 备注



此方法旨在在派生类中被重写。

## 另请参阅

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
