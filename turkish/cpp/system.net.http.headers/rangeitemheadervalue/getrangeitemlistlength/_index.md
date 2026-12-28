---
title: "System::Net::Http::Headers::RangeItemHeaderValue::GetRangeItemListLength yöntemi"
linktitle: "GetRangeItemListLength"
second_title: "Aspose.Font C++ için"
description: "System::Net::Http::Headers::RangeItemHeaderValue::GetRangeItemListLength yöntemi. Belirtilen konumdan verilen bir dizeyi C++ içinde RangeItemHeaderValue sınıfı örneklerinin koleksiyonuna dönüştürür."
type: docs
weight: 800
url: /tr/cpp/system.net.http.headers/rangeitemheadervalue/getrangeitemlistlength/
---
## RangeItemHeaderValue::GetRangeItemListLength method


Belirtilen konumdan itibaren verilen dizeyi RangeItemHeaderValue sınıfı örneklerinin koleksiyonuna dönüştürür.

```cpp
static int32_t System::Net::Http::Headers::RangeItemHeaderValue::GetRangeItemListLength(String input, int32_t startIndex, System::SharedPtr<Collections::Generic::ICollection<System::SharedPtr<RangeItemHeaderValue>>> rangeCollection)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| girdi | Dize | Ayrıştırılacak bir dize. |
| startIndex | int32_t | Ayrıştırma için başlangıç konumu. |
| rangeCollection | System::SharedPtr\<Collections::Generic::ICollection\<System::SharedPtr\<RangeItemHeaderValue\>\>\> | Ayrıştırılmış bir koleksiyonun atanacağı bir örnek. |

### ReturnValue

Ayrıştırılmış bir alt dizenin uzunluğu, aksi takdirde 0.

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [RangeItemHeaderValue](../)
* Namespace [System::Net::Http::Headers](../../)
* Library [Aspose.Font for C++](../../../)
