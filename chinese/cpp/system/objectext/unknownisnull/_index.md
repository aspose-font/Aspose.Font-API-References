---
title: "System::ObjectExt::UnknownIsNull 方法"
linktitle: "UnknownIsNull"
second_title: "Aspose.Font 适用于 C++"
description: "System::ObjectExt::UnknownIsNull 方法。检查未知类型对象是否为 nullptr。针对标量类型在 C++ 中的重载。"
type: docs
weight: 1900
url: /zh/cpp/system/objectext/unknownisnull/
---
## ObjectExt::UnknownIsNull(T) method


检查未知类型对象是否为 nullptr。针对标量类型的重载。

```cpp
template<typename T> static std::enable_if<std::is_scalar<T>::value, bool>::type System::ObjectExt::UnknownIsNull(T obj)
```


| 参数 | 描述 |
| --- | --- |
| T | [Object](../../object/) 类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | T | [Object](../../object/) 用于检查。 |

### ReturnValue

始终返回 false。

## 另请参阅

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::UnknownIsNull(T) method


检查未知类型对象是否为 nullptr。针对非标量类型的重载。

```cpp
template<typename T> static std::enable_if<!std::is_scalar<T>::value, bool>::type System::ObjectExt::UnknownIsNull(T obj)
```


| 参数 | 描述 |
| --- | --- |
| T | [Object](../../object/) 类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | T | [Object](../../object/) 用于检查。 |

### ReturnValue

如果 'obj == nullptr' 为真，则返回 true；否则返回 false。

## 另请参阅

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
