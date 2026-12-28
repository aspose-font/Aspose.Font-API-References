---
title: "System::Collections::Generic::List::ConvertAll metodu"
linktitle: "ConvertAll"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::List::ConvertAll metodu. C++'de farklı bir tipe dönüştürülmüş öğelerin bir listesini oluşturur."
type: docs
weight: 1300
url: /tr/cpp/system.collections.generic/list/convertall/
---
## List::ConvertAll method


Farklı bir türe dönüştürülmüş öğelerden bir liste oluşturur.

```cpp
template<typename OutputType> SharedPtr<List<OutputType>> System::Collections::Generic::List<T>::ConvertAll(Converter<T, OutputType> converter)
```


| Parametre | Açıklama |
| --- | --- |
| OutputType | Çıktı liste öğe tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| converter | Converter\<T, OutputType\> | [Converter](../../../system/converter/) öğelerin dönüştürülmesi için kullanılacak. |

### ReturnValue

Dönüştürülmüş öğelerin yeni oluşturulmuş listesi.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [Converter](../../../system/converter/)
* Class [List](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
