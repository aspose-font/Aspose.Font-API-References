---
title: "System::ObjectExt::UnboxToNullable yöntemi"
linktitle: "UnboxToNullable"
second_title: "Aspose.Font C++ için"
description: "System::ObjectExt::UnboxToNullable yöntemi. Nesneyi nullable tipe kutusuz hale getirir."
type: docs
weight: 1800
url: /tr/cpp/system/objectext/unboxtonullable/
---
## ObjectExt::UnboxToNullable method


Nesneyi nullable tipe kutudan çıkarır.

```cpp
template<class T> static Nullable<T> System::ObjectExt::UnboxToNullable(const SmartPtr<Object> &obj, bool safe=true)
```


| Parametre | Açıklama |
| --- | --- |
| T | Hedef tip. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) unbox etmek için. |
| güvenli | bool | Doğruysa, başarısızlıkta nullptr döndürür, aksi takdirde InvalidCastException fırlatır. |

### ReturnValue

Kutusuz nullable değer (null olabilir).

## Ayrıca Bakınız

* Class [Nullable](../../nullable/)
* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
