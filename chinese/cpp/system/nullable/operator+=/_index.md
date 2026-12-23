---
title: "System::Nullable::operator+= 方法"
linktitle: "operator+="
second_title: "Aspose.Font 适用于 C++"
description: "System::Nullable::operator+= 方法。对当前对象表示的值应用 operator+=()，使用指定的 Nullable 对象表示的值作为右侧参数（C++）。"
type: docs
weight: 1300
url: /zh/cpp/system/nullable/operator+=/
---
## Nullable::operator+=(const Nullable\<T1\>\&) method


对当前对象表示的值应用 [operator+=()](./)，使用指定的 [Nullable](../) 对象表示的值作为右侧参数。

```cpp
template<typename T1> Nullable<T> System::Nullable<T>::operator+=(const Nullable<T1> &other)
```


| 参数 | 描述 |
| --- | --- |
| T1 | 用于作为 [operator+=()](./) 右侧参数的 [Nullable](../) 对象的底层类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | 用于作为对当前对象表示的值应用的 [operator+=()](./) 的右侧参数的 [Nullable](../) 对象的常量引用。 |

### ReturnValue

对自身的引用

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator+=(const T1\&) method


对当前对象表示的值应用 [operator+=()](./)，使用指定的值作为右侧参数。

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, Nullable<T>>::type System::Nullable<T>::operator+=(const T1 &other)
```


| 参数 | 描述 |
| --- | --- |
| T1 | 作为 [operator+=()](./) 右侧值的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | const T1\& | 用于对当前对象表示的值应用的 [operator+=()](./) 的右侧值的常量引用。 |

### ReturnValue

对自身的引用

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator+=(std::nullptr_t) method


重置当前对象，使其表示 null 值。

```cpp
Nullable<T> System::Nullable<T>::operator+=(std::nullptr_t)
```


### ReturnValue

自身的副本

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
