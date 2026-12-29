---
title: "System::Text::Json::Serialization::Metadata::UnboxRef method"
linktitle: "UnboxRef"
second_title: "Aspose.Font per C++"
description: "System::Text::Json::Serialization::Metadata::UnboxRef method. Unboxa un tipo valore boxed in un riferimento mutabile consentendo la modifica in loco del valore boxed. Supporta solo wrapper BoxedValue<T>, per tipi valore non derivati da Object in C++."
type: docs
weight: 2400
url: /it/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Unboxa un tipo valore boxed in un riferimento mutabile consentendo la modifica in loco del valore boxed. Supporta solo wrapper [BoxedValue<T>](../../system/boxedvalue/), per tipi valore non derivati da [Object](../../system/object/).

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo valore non derivato da [Object](../../system/object/). |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) da unboxare. |

### ReturnValue

Riferimento mutabile al valore memorizzato.

## Vedi anche

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Unboxa un tipo valore boxed in un riferimento mutabile consentendo la modifica in loco del valore boxed. Supporta sia wrapper [BoxedValue<T>](../../system/boxedvalue/) che istanze raw T.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo valore derivato da [Object](../../system/object/). |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) da unboxare. |

### ReturnValue

Riferimento mutabile al valore memorizzato.

## Vedi anche

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
