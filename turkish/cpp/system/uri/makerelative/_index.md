---
title: "System::Uri::MakeRelative metodu"
linktitle: "MakeRelative"
second_title: "Aspose.Font C++ için"
description: "System::Uri::MakeRelative metodu. C++'ta iki Uri örneği arasındaki farkı belirler."
type: docs
weight: 3000
url: /tr/cpp/system/uri/makerelative/
---
## Uri::MakeRelative method


İki [Uri](../) örneği arasındaki farkı belirler.

```cpp
String System::Uri::MakeRelative(const SharedPtr<Uri> &toUri)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| toUri | const SharedPtr\<Uri\>\& | Geçerli URI ile karşılaştırılacak URI |

### ReturnValue

Eğer geçerli nesne ve **toUri** tarafından temsil edilen URI'lerin ana bilgisayar adı ve şeması aynı ise, bu yöntem geçerli URI örneğine eklendiğinde **toUri** sonucunu veren göreli bir [String](../../string/) döndürür. Ana bilgisayar adı veya şema farklı ise, bu yöntem **uri** parametresini temsil eden bir [String](../../string/) döndürür.

## Ayrıca Bakınız

* Class [String](../../string/)
* Typedef [SharedPtr](../../sharedptr/)
* Class [Uri](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
