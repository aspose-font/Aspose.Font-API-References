---
title: "System::Collections::Generic::List::ConvertAll method"
linktitle: "ConvertAll"
second_title: "Aspose.Font för C++"
description: "System::Collections::Generic::List::ConvertAll method. Skapar en lista med element konverterade till en annan typ i C++."
type: docs
weight: 1300
url: /sv/cpp/system.collections.generic/list/convertall/
---
## List::ConvertAll method


Skapar en lista med element konverterade till en annan typ.

```cpp
template<typename OutputType> SharedPtr<List<OutputType>> System::Collections::Generic::List<T>::ConvertAll(Converter<T, OutputType> converter)
```


| Parameter | Beskrivning |
| --- | --- |
| OutputType | Utdata listans elementtyp. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| converter | Converter\<T, OutputType\> | [Converter](../../../system/converter/) att använda för konvertering av objekt. |

### ReturnValue

En ny skapad lista med konverterade element.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [Converter](../../../system/converter/)
* Class [List](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
