---
title: "System::Text::CodePagesEncodingProvider sınıfı"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font C++ için"
description: "System::Text::CodePagesEncodingProvider sınıfı. C++'ta belirli kod sayfaları için kodlamalar sağlayan bir kodlama sağlayıcısını temsil eder."
type: docs
weight: 200
url: /tr/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


Belirli kod sayfaları için kodlamalar sağlayan bir kodlama sağlayıcısını temsil eder.

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [get_Instance](./get_instance/)() | [CodePagesEncodingProvider](./) tekil örneğini alır. |
| [GetEncoding](./getencoding/)(const String\&) override | Belirtilen adla ilişkili kodlamayı alır. |
| [GetEncoding](./getencoding/)(int) override | Belirtilen kod sayfası tanımlayıcısıyla ilişkili kodlamayı alır. |
## Açıklamalar


Bu sınıf genellikle standart [Encoding](../encoding/) sınıfında varsayılan olarak desteklenmeyen ve aksi takdirde yalnızca masaüstü .NET Framework'te bulunan [Windows](../../system.windows/) kod sayfaları (ör. Windows-1252, ISO-8859-1) için kodlamaları kaydetmek ve almak amacıyla kullanılır.
## Ayrıca Bakınız

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
