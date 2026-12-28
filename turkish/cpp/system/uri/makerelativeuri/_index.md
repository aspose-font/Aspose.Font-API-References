---
title: "System::Uri::MakeRelativeUri metodu"
linktitle: "MakeRelativeUri"
second_title: "Aspose.Font C++ için"
description: "System::Uri::MakeRelativeUri metodu. C++'ta geçerli ve belirtilen Uri nesneleri tarafından temsil edilen URI'ler arasındaki farkı belirler."
type: docs
weight: 3100
url: /tr/cpp/system/uri/makerelativeuri/
---
## Uri::MakeRelativeUri method


[Uri](../) nesneleri tarafından temsil edilen geçerli ve belirtilen URI'ler arasındaki farkı belirler.

```cpp
SharedPtr<Uri> System::Uri::MakeRelativeUri(const SharedPtr<Uri> &uri)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| uri | const SharedPtr\<Uri\>\& | Karşılaştırılan değer |

### ReturnValue

Geçerli nesne ve **toUri** tarafından temsil edilen URI'lerin ana bilgisayar adı ve şeması aynıysa, bu metod mevcut URI örneğine eklendiğinde **toUri** elde edilen göreli bir [Uri](../) döndürür. Ana bilgisayar adı veya şema farklıysa, bu metod **uri** parametresini temsil eden bir [Uri](../) nesnesi döndürür.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [Uri](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
