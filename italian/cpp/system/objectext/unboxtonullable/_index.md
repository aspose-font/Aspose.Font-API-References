---
title: "System::ObjectExt::UnboxToNullable metodo"
linktitle: "UnboxToNullable"
second_title: "Aspose.Font per C++"
description: "System::ObjectExt::UnboxToNullable metodo. Estrae l'object in tipo nullable in C++."
type: docs
weight: 1800
url: /it/cpp/system/objectext/unboxtonullable/
---
## ObjectExt::UnboxToNullable method


Deincapsula l'oggetto in tipo nullable.

```cpp
template<class T> static Nullable<T> System::ObjectExt::UnboxToNullable(const SmartPtr<Object> &obj, bool safe=true)
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo di destinazione. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) da unboxare. |
| sicuro | bool | Se true, restituisce nullptr in caso di errore, altrimenti lancia InvalidCastException. |

### ReturnValue

Valore nullable non incapsulato (potrebbe essere null).

## Vedi anche

* Class [Nullable](../../nullable/)
* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
