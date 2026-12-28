---
title: "System::ObjectExt::ObjectToUnknown yöntemi"
linktitle: "ObjectToUnknown"
second_title: "Aspose.Font C++ için"
description: "System::ObjectExt::ObjectToUnknown yöntemi. Object'i bilinmeyen tipe dönüştürür, C++'ta akıllı gösterici tipi ve kutulanmış değer durumlarını ele alır."
type: docs
weight: 1400
url: /tr/cpp/system/objectext/objecttounknown/
---
## ObjectExt::ObjectToUnknown(SmartPtr\<Object\>) method


[Object](../../object/) nesnesini bilinmeyen tipe dönüştürür, akıllı gösterici tipi ve kutulanmış değer durumlarını ele alır.

```cpp
template<typename T> static std::enable_if<!IsSmartPtr<T>::value, T>::type System::ObjectExt::ObjectToUnknown(SmartPtr<Object> obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | [Object](../../object/) nesnesinin dönüştürüleceği tip. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | SmartPtr\<Object\> | Dönüştürülecek [Object](../../object/). |

### ReturnValue

Kutulanmamış değer ya da dönüştürülmüş gösterici.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::ObjectToUnknown(SmartPtr\<Object\>) method


[Object](../../object/) nesnesini bilinmeyen tipe dönüştürür, akıllı gösterici tipi ve kutulanmış değer durumlarını ele alır.

```cpp
template<typename T> static std::enable_if<IsSmartPtr<T>::value, T>::type System::ObjectExt::ObjectToUnknown(SmartPtr<Object> obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | [Object](../../object/) nesnesinin dönüştürüleceği tip. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | SmartPtr\<Object\> | Dönüştürülecek [Object](../../object/). |

### ReturnValue

Kutulanmamış değer ya da dönüştürülmüş gösterici.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
