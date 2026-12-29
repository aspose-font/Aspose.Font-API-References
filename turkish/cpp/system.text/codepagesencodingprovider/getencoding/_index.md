---
title: "System::Text::CodePagesEncodingProvider::GetEncoding yöntemi"
linktitle: "GetEncoding"
second_title: "Aspose.Font C++ için"
description: "System::Text::CodePagesEncodingProvider::GetEncoding yöntemi. C++'ta belirtilen adla ilişkili kodlamayı alır."
type: docs
weight: 200
url: /tr/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


Belirtilen adla ilişkili kodlamayı alır.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| name | const String\& | Alınacak kodlamanın adı. |

### ReturnValue

Belirtilen adla ilişkili [Encoding](../../encoding/) nesnesine bir shared pointer, ya da bu sağlayıcı tarafından desteklenmiyorsa nullptr.
## Açıklamalar



Kod sayfasına özgü kodlama çözümlemesi sağlamak için temel sınıf yöntemini geçersiz kılar.

## Ayrıca Bakınız

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


Belirtilen kod sayfası tanımlayıcısıyla ilişkili kodlamayı alır.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kod sayfası | int | Alınacak kodlamanın kod sayfası tanımlayıcısı. |

### ReturnValue

Belirtilen kod sayfasıyla ilişkili [Encoding](../../encoding/) nesnesine bir shared pointer, ya da bu sağlayıcı tarafından desteklenmiyorsa nullptr.
## Açıklamalar



Kod sayfasına özgü kodlama çözümlemesi sağlamak için temel sınıf yöntemini geçersiz kılar.

## Ayrıca Bakınız

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
