---
title: "System::Text::EncodingProvider::GetEncoding yöntemi"
linktitle: "GetEncoding"
second_title: "Aspose.Font C++ için"
description: "System::Text::EncodingProvider::GetEncoding yöntemi. C++'ta belirtilen adla ilişkili kodlamayı alır."
type: docs
weight: 100
url: /tr/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


Belirtilen adla ilişkili kodlamayı alır.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| name | const String\& | Alınacak kodlamanın adı. |

### ReturnValue

Belirtilen adla ilişkili [Encoding](../../encoding/) nesnesine bir shared pointer, ya da bu sağlayıcı tarafından desteklenmiyorsa nullptr.
## Açıklamalar



Bu yöntem, türetilmiş bir sınıfta geçersiz kılınmak üzere tasarlanmıştır.

## Ayrıca Bakınız

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


Belirtilen kod sayfası tanımlayıcısıyla ilişkili kodlamayı alır.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kod sayfası | int | Alınacak kodlamanın kod sayfası tanımlayıcısı. |

### ReturnValue

Belirtilen kod sayfasıyla ilişkili [Encoding](../../encoding/) nesnesine bir shared pointer, ya da bu sağlayıcı tarafından desteklenmiyorsa nullptr.
## Açıklamalar



Bu yöntem, türetilmiş bir sınıfta geçersiz kılınmak üzere tasarlanmıştır.

## Ayrıca Bakınız

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
