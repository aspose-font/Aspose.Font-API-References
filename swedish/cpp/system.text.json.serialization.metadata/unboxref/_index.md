---
title: "System::Text::Json::Serialization::Metadata::UnboxRef-metod"
linktitle: "UnboxRef"
second_title: "Aspose.Font för C++"
description: "System::Text::Json::Serialization::Metadata::UnboxRef-metod. Avboxar en inlåst värdetyp till en muterbar referens som möjliggör modifiering på plats av det inlåsta värdet. Stöder endast BoxedValue<T>-omslag, för värdetyper som inte är härledda från Object i C++."
type: docs
weight: 2400
url: /sv/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Avboxar en inlåst värdetyp till en muterbar referens som möjliggör modifiering på plats av det inlåsta värdet. Stöder endast [BoxedValue<T>](../../system/boxedvalue/)-omslag, för värdetyper som inte är härledda från [Object](../../system/object/).

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Värdetyp som inte är härledd från [Object](../../system/object/). |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) att avboxa. |

### ReturnValue

Muterbar referens till det lagrade värdet.

## Se även

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Avboxar en inlåst värdetyp till en muterbar referens som möjliggör modifiering på plats av det inlåsta värdet. Stöder både [BoxedValue<T>](../../system/boxedvalue/)-omslag och råa T‑instanser.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Värdetyp härledd från [Object](../../system/object/). |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) att avboxa. |

### ReturnValue

Muterbar referens till det lagrade värdet.

## Se även

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
