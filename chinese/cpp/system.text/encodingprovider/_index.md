---
title: "System::Text::EncodingProvider 类"
linktitle: "EncodingProvider"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::EncodingProvider 类。表示提供字符编码信息的编码提供程序的基类，适用于 C++。"
type: docs
weight: 2100
url: /zh/cpp/system.text/encodingprovider/
---
## EncodingProvider class


表示提供字符编码信息的编码提供程序的基类。

```cpp
class EncodingProvider : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [GetEncoding](./getencoding/)(const String\&) | 获取与指定名称关联的编码。 |
| virtual [GetEncoding](./getencoding/)(int) | 获取与指定代码页标识符关联的编码。 |
## 备注


派生类覆盖 GetEncoding 方法，以提供对特定字符编码的支持或覆盖系统的默认编码解析行为。
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
