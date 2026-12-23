---
title: "System::MakeWeakPtr 方法"
linktitle: "MakeWeakPtr"
second_title: "Aspose.Font 适用于 C++"
description: "System::MakeWeakPtr 方法。将原始指针转换为弱指针。针对 const 指针的重载。当在 C# 方法中使用 ''this'' 变量且在 C++ 中被翻译为 const 时，这非常有用。"
type: docs
weight: 27200
url: /zh/cpp/system/makeweakptr/
---
## System::MakeWeakPtr(const X *) method


将原始指针转换为弱指针。针对 const 指针的重载。当在 C# 方法中使用 'this' 变量且在 C++ 中被翻译为 const 时，这非常有用。

```cpp
template<class X> SmartPtr<X> System::MakeWeakPtr(const X *p)
```


| 参数 | 描述 |
| --- | --- |
| X | 指向的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| p | const X * | 原始指针指向对象。 |

### ReturnValue

弱智能指针指向对象。

## 另请参阅

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeWeakPtr(X *) method


将原始指针转换为弱指针。

```cpp
template<class X> SmartPtr<X> System::MakeWeakPtr(X *p)
```


| 参数 | 描述 |
| --- | --- |
| X | 指向的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| p | X * | 原始指针指向对象。 |

### ReturnValue

弱智能指针指向对象。

## 另请参阅

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
