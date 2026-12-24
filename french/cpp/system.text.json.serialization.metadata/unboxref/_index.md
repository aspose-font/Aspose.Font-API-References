---
title: "méthode System::Text::Json::Serialization::Metadata::UnboxRef"
linktitle: "UnboxRef"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Text::Json::Serialization::Metadata::UnboxRef. Déballe un type valeur encapsulé en une référence mutable permettant la modification en place de la valeur encapsulée. Prend en charge uniquement les enveloppes BoxedValue<T>, pour les types valeur qui ne dérivent pas de Object en C++."
type: docs
weight: 2400
url: /fr/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Déballe un type valeur encapsulé en une référence mutable permettant la modification en place de la valeur encapsulée. Prend en charge uniquement les enveloppes [BoxedValue<T>](../../system/boxedvalue/), pour les types valeur qui ne dérivent pas de [Object](../../system/object/).

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Paramètre | Description |
| --- | --- |
| T | Type valeur qui ne dérive pas de [Object](../../system/object/). |

| Paramètre | Type | Description |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) à déballer. |

### ReturnValue

Référence mutable à la valeur stockée.

## Voir aussi

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Déballe un type valeur encapsulé en une référence mutable permettant la modification en place de la valeur encapsulée. Prend en charge à la fois les enveloppes [BoxedValue<T>](../../system/boxedvalue/) et les instances brutes de T.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Paramètre | Description |
| --- | --- |
| T | Type valeur dérivé de [Object](../../system/object/). |

| Paramètre | Type | Description |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) à déballer. |

### ReturnValue

Référence mutable à la valeur stockée.

## Voir aussi

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
