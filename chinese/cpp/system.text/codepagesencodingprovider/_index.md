---
title: "System::Text::CodePagesEncodingProvider 类"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::CodePagesEncodingProvider 类。表示一个在 C++ 中为特定代码页提供编码的编码提供程序。"
type: docs
weight: 200
url: /zh/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


表示提供特定代码页编码的编码提供程序。

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [get_Instance](./get_instance/)() | 获取 [CodePagesEncodingProvider](./) 的单例实例。 |
| [GetEncoding](./getencoding/)(const String\&) override | 获取与指定名称关联的编码。 |
| [GetEncoding](./getencoding/)(int) override | 获取与指定代码页标识符关联的编码。 |
## 备注


此类通常用于注册和检索 [Windows](../../system.windows/) 代码页（例如 Windows-1252、ISO-8859-1）的编码，这些编码在标准的 [Encoding](../encoding/) 类中默认不受支持，且仅在桌面 .NET Framework 中可用。
## 另请参阅

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
