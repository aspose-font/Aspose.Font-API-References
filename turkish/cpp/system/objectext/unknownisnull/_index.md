---
title: "System::ObjectExt::UnknownIsNull yöntemi"
linktitle: "UnknownIsNull"
second_title: "Aspose.Font C++ için"
description: "System::ObjectExt::UnknownIsNull yöntemi. Bilinmeyen tip nesnesinin nullptr olup olmadığını kontrol eder. C++'de skaler tipler için aşırı yükleme."
type: docs
weight: 1900
url: /tr/cpp/system/objectext/unknownisnull/
---
## ObjectExt::UnknownIsNull(T) method


Bilinmeyen tip nesnesinin nullptr olup olmadığını denetler. Skaler tipler için aşırı yükleme.

```cpp
template<typename T> static std::enable_if<std::is_scalar<T>::value, bool>::type System::ObjectExt::UnknownIsNull(T obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | [Object](../../object/) türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | T | [Object](../../object/) kontrol etmek için. |

### ReturnValue

Her zaman yanlış döndürür.

## Ayrıca Bakınız

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::UnknownIsNull(T) method


Bilinmeyen tip nesnesinin nullptr olup olmadığını denetler. Skaler olmayan tipler için aşırı yükleme.

```cpp
template<typename T> static std::enable_if<!std::is_scalar<T>::value, bool>::type System::ObjectExt::UnknownIsNull(T obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | [Object](../../object/) türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | T | [Object](../../object/) kontrol etmek için. |

### ReturnValue

'obj == nullptr' doğruysa true, aksi takdirinde false.

## Ayrıca Bakınız

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
