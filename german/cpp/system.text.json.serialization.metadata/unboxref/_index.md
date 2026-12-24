---
title: "System::Text::Json::Serialization::Metadata::UnboxRef Methode"
linktitle: "UnboxRef"
second_title: "Aspose.Font für C++"
description: "System::Text::Json::Serialization::Metadata::UnboxRef Methode. Entpackt einen verpackten Werttyp zu einer veränderbaren Referenz, die eine In‑Place‑Modifikation des verpackten Werts ermöglicht. Unterstützt ausschließlich BoxedValue<T>-Wrapper für Werttypen, die nicht von Object in C++ abgeleitet sind."
type: docs
weight: 2400
url: /de/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Entpackt einen verpackten Werttyp zu einer veränderbaren Referenz, die eine In‑Place‑Modifikation des verpackten Werts ermöglicht. Unterstützt ausschließlich [BoxedValue<T>](../../system/boxedvalue/) Wrapper für Werttypen, die nicht von [Object](../../system/object/) abgeleitet sind.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Werttyp, der nicht von [Object](../../system/object/) abgeleitet ist. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) zum Entpacken. |

### ReturnValue

Veränderbare Referenz auf den gespeicherten Wert.

## Siehe auch

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Entpackt einen verpackten Werttyp zu einer veränderbaren Referenz, die eine In‑Place‑Modifikation des verpackten Werts ermöglicht. Unterstützt sowohl [BoxedValue<T>](../../system/boxedvalue/) Wrapper als auch rohe T‑Instanzen.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Werttyp, der von [Object](../../system/object/) abgeleitet ist. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) zum Entpacken. |

### ReturnValue

Veränderbare Referenz auf den gespeicherten Wert.

## Siehe auch

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
