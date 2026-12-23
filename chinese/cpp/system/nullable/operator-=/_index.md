---
title: "System::Nullable::operator-= 方法"
linktitle: "operator-="
second_title: "Aspose.Font 适用于 C++"
description: "System::Nullable::operator-= 方法。在 C++ 中，将 operator-=() 应用于当前对象所表示的值，使用指定的 Nullable 对象所表示的值作为右侧参数。"
type: docs
weight: 1500
url: /zh/cpp/system/nullable/operator-=/
---
## Nullable::operator-=(const Nullable\<T1\>\&) method


将 [operator-=()](./) 应用于当前对象所表示的值，使用指定的 [Nullable](../) 对象所表示的值作为右侧参数。

```cpp
template<typename T1> Nullable<T> System::Nullable<T>::operator-=(const Nullable<T1> &other)
```


| 参数 | 描述 |
| --- | --- |
| T1 | 一个 [Nullable](../) 对象的底层类型，其所表示的值用作 [operator-=()](./) 的右侧参数。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | 对 [Nullable](../) 对象的常量引用，其所表示的值用作应用于当前对象所表示的值的 [operator-=()](./) 的右侧参数。 |

### ReturnValue

对自身的引用

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator-=(const T1\&) method


将 [operator-=()](./) 应用于当前对象所表示的值，使用指定的值作为右侧参数。

```cpp
template<typename T1,typename> std::enable_if<!IsNullable<T1>::value, Nullable<T>>::type System::Nullable<T>::operator-=(const T1 &other)
```


| 参数 | 描述 |
| --- | --- |
| T1 | [operator-=()](./) 的右侧值所使用的值的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | const T1\& | 对用于当前对象所表示的值的 [operator-=()](./) 的右侧值的常量引用。 |

### ReturnValue

对自身的引用

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator-=(T1) method


返回一个表示空值的 [Nullable](../) 类实例。

```cpp
template<typename T1,typename> Nullable<T> System::Nullable<T>::operator-=(T1)
```

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
