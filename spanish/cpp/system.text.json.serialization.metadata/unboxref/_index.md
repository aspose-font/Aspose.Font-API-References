---
title: "Método System::Text::Json::Serialization::Metadata::UnboxRef"
linktitle: "UnboxRef"
second_title: "Aspose.Font para C++"
description: "Método System::Text::Json::Serialization::Metadata::UnboxRef. Desempaqueta un tipo de valor empaquetado a una referencia mutable que permite la modificación in situ del valor empaquetado. Soporta únicamente envoltorios BoxedValue<T>, para tipos de valor que no derivan de Object en C++."
type: docs
weight: 2400
url: /es/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Desempaqueta un tipo de valor empaquetado a una referencia mutable que permite la modificación in situ del valor empaquetado. Soporta únicamente envoltorios [BoxedValue<T>](../../system/boxedvalue/), para tipos de valor que no derivan de [Object](../../system/object/).

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parámetro | Descripción |
| --- | --- |
| T | Tipo de valor que no deriva de [Object](../../system/object/). |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) para desempaquetar. |

### ReturnValue

Referencia mutable al valor almacenado.

## Ver también

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Desempaqueta un tipo de valor empaquetado a una referencia mutable que permite la modificación in situ del valor empaquetado. Soporta tanto envoltorios [BoxedValue<T>](../../system/boxedvalue/) como instancias crudas de T.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parámetro | Descripción |
| --- | --- |
| T | Tipo de valor que deriva de [Object](../../system/object/). |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) para desempaquetar. |

### ReturnValue

Referencia mutable al valor almacenado.

## Ver también

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
