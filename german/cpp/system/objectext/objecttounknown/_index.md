---
title: "System::ObjectExt::ObjectToUnknown Methode"
linktitle: "ObjectToUnknown"
second_title: "Aspose.Font für C++"
description: "System::ObjectExt::ObjectToUnknown Methode. Konvertiert Object in einen unbekannten Typ und behandelt sowohl Smart‑Pointer‑Typen als auch Boxed‑Value‑Situationen in C++."
type: docs
weight: 1400
url: /de/cpp/system/objectext/objecttounknown/
---
## ObjectExt::ObjectToUnknown(SmartPtr\<Object\>) method


Konvertiert [Object](../../object/) in einen unbekannten Typ und behandelt sowohl Smart‑Pointer‑Typen als auch Boxed‑Value‑Situationen.

```cpp
template<typename T> static std::enable_if<!IsSmartPtr<T>::value, T>::type System::ObjectExt::ObjectToUnknown(SmartPtr<Object> obj)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Typ, in den [Object](../../object/) konvertiert werden soll. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | SmartPtr\<Object\> | [Object](../../object/) zum Konvertieren. |

### ReturnValue

Entweder ungepackter Wert oder konvertierter Zeiger.

## Siehe auch

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::ObjectToUnknown(SmartPtr\<Object\>) method


Konvertiert [Object](../../object/) in einen unbekannten Typ und behandelt sowohl Smart‑Pointer‑Typen als auch bpxed‑Value‑Situationen.

```cpp
template<typename T> static std::enable_if<IsSmartPtr<T>::value, T>::type System::ObjectExt::ObjectToUnknown(SmartPtr<Object> obj)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Typ, in den [Object](../../object/) konvertiert werden soll. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | SmartPtr\<Object\> | [Object](../../object/) zum Konvertieren. |

### ReturnValue

Entweder ungepackter Wert oder konvertierter Zeiger.

## Siehe auch

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
