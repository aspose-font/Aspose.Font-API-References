---
title: "System::Uri::Compare yöntemi"
linktitle: "Karşılaştır"
second_title: "Aspose.Font C++ için"
description: "System::Uri::Compare yöntemi. Belirtilen karşılaştırma kurallarını kullanarak belirtilen Uri nesnelerini karşılaştırır (C++)."
type: docs
weight: 3500
url: /tr/cpp/system/uri/compare/
---
## Uri::Compare method


Belirtilen karşılaştırma kurallarını kullanarak belirtilen [Uri](../) nesnelerini karşılaştırır.

```cpp
static int32_t System::Uri::Compare(const SharedPtr<Uri> &uri1, const SharedPtr<Uri> &uri2, UriComponents partsToCompare, UriFormat compareFormat, StringComparison comparisonType)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| uri1 | const SharedPtr\<Uri\>\& | İlk karşılaştırılan |
| uri2 | const SharedPtr\<Uri\>\& | İkinci karşılaştırılan |
| partsToCompare | UriComponents | **uri1** ve **uri2**'nin karşılaştırılacak bölümlerini belirtir |
| compareFormat | UriFormat | URI bileşenleri karşılaştırıldığında kullanılan karakter kaçışını belirtir |
| comparisonType | StringComparison | [StringComparison](../../stringcomparison/) değerlerinden biri |

### ReturnValue

**uri1**, **uri2**'den küçükse negatif bir değer; uri1 ve uri2 eşitse 0; **uri1**, **uri2**'den büyükse pozitif bir değer

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Enum [UriComponents](../../uricomponents/)
* Enum [UriFormat](../../uriformat/)
* Enum [StringComparison](../../stringcomparison/)
* Class [Uri](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
