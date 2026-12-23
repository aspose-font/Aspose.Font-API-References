---
title: "System::ObjectExt::ObjectToUnknown 方法"
linktitle: "ObjectToUnknown"
second_title: "Aspose.Font 适用于 C++"
description: "System::ObjectExt::ObjectToUnknown 方法。将 Object 转换为未知类型，处理 C++ 中智能指针类型和已装箱值的情况。"
type: docs
weight: 1400
url: /zh/cpp/system/objectext/objecttounknown/
---
## ObjectExt::ObjectToUnknown(SmartPtr\<Object\>) method


将 [Object](../../object/) 转换为未知类型，处理智能指针类型和已装箱值的情况。

```cpp
template<typename T> static std::enable_if<!IsSmartPtr<T>::value, T>::type System::ObjectExt::ObjectToUnknown(SmartPtr<Object> obj)
```


| 参数 | 描述 |
| --- | --- |
| T | 要将 [Object](../../object/) 转换成的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | SmartPtr\<Object\> | 要转换的 [Object](../../object/)。 |

### ReturnValue

可以是已解箱的值或已转换的指针。

## 另请参阅

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::ObjectToUnknown(SmartPtr\<Object\>) method


将 [Object](../../object/) 转换为未知类型，处理智能指针类型和已装箱值的情况。

```cpp
template<typename T> static std::enable_if<IsSmartPtr<T>::value, T>::type System::ObjectExt::ObjectToUnknown(SmartPtr<Object> obj)
```


| 参数 | 描述 |
| --- | --- |
| T | 要将 [Object](../../object/) 转换成的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | SmartPtr\<Object\> | 要转换的 [Object](../../object/)。 |

### ReturnValue

可以是已解箱的值或已转换的指针。

## 另请参阅

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
