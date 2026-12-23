---
title: "System::Text::CodePagesEncodingProvider::GetEncoding 方法"
linktitle: "GetEncoding"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::CodePagesEncodingProvider::GetEncoding 方法。获取 C++ 中与指定名称关联的编码。"
type: docs
weight: 200
url: /zh/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


获取与指定名称关联的编码。

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | const String\& | 要检索的编码名称。 |

### ReturnValue

一个指向与指定名称关联的 [Encoding](../../encoding/) 对象的共享指针，如果此提供程序不支持该编码，则为 nullptr。
## 备注



重写基类方法，以提供特定代码页的编码解析。

## 另请参阅

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


获取与指定代码页标识符关联的编码。

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 代码页 | int | 要检索的编码的代码页标识符。 |

### ReturnValue

一个指向与指定代码页关联的 [Encoding](../../encoding/) 对象的共享指针，如果此提供程序不支持该编码，则为 nullptr。
## 备注



重写基类方法，以提供特定代码页的编码解析。

## 另请参阅

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
