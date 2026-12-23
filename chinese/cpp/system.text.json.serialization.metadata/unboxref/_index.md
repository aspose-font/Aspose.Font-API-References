---
title: "System::Text::Json::Serialization::Metadata::UnboxRef 方法"
linktitle: "UnboxRef"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Json::Serialization::Metadata::UnboxRef 方法。将装箱的值类型解箱为可变引用，以便在原位修改装箱的值。仅支持 BoxedValue<T> 包装器，适用于 C++ 中未从 Object 派生的值类型。"
type: docs
weight: 2400
url: /zh/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


将装箱的值类型解箱为可变引用，以便在原位修改装箱的值。仅支持 [BoxedValue<T>](../../system/boxedvalue/) 包装器，适用于未从 [Object](../../system/object/) 派生的值类型。

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| 参数 | 描述 |
| --- | --- |
| T | 值类型未从 [Object](../../system/object/) 派生。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) 进行解箱。 |

### ReturnValue

存储值的可变引用。

## 另请参阅

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


将装箱的值类型解箱为可变引用，以便在原位修改装箱的值。支持 [BoxedValue<T>](../../system/boxedvalue/) 包装器和原始 T 实例两者。

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| 参数 | 描述 |
| --- | --- |
| T | 值类型从 [Object](../../system/object/) 派生。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) 进行解箱。 |

### ReturnValue

存储值的可变引用。

## 另请参阅

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
