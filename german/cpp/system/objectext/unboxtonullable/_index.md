---
title: "System::ObjectExt::UnboxToNullable Methode"
linktitle: "UnboxToNullable"
second_title: "Aspose.Font für C++"
description: "System::ObjectExt::UnboxToNullable Methode. Entpackt das Objekt in einen Nullable‑Typ in C++."
type: docs
weight: 1800
url: /de/cpp/system/objectext/unboxtonullable/
---
## ObjectExt::UnboxToNullable method


Entpackt Objekt zu Nullable-Typ.

```cpp
template<class T> static Nullable<T> System::ObjectExt::UnboxToNullable(const SmartPtr<Object> &obj, bool safe=true)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Zieltyp. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) zum Entpacken. |
| sicher | bool | Wenn true, wird bei einem Fehlschlag nullptr zurückgegeben, andernfalls wird InvalidCastException ausgelöst. |

### ReturnValue

Entpackter Nullable‑Wert (kann null sein).

## Siehe auch

* Class [Nullable](../../nullable/)
* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
