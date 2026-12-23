---
title: "System::Nullable::operator<= 方法"
linktitle: "operator<="
second_title: "Aspose.Font 适用于 C++"
description: "System::Nullable::operator<= 方法。通过对这些值应用 operator<=()，确定当前对象表示的值是否小于或等于指定的 Nullable 对象表示的值（C++）。"
type: docs
weight: 1700
url: /zh/cpp/system/nullable/operator_=/
---
## Nullable::operator<=(const Nullable\<T1\>\&) const method


通过对这些值应用 [operator<=()](./)，确定当前对象表示的值是否小于或等于指定的 [Nullable](../) 对象表示的值。

```cpp
template<typename T1> bool System::Nullable<T>::operator<=(const Nullable<T1> &other) const
```


| 参数 | 描述 |
| --- | --- |
| T1 | 用于比较的 [Nullable](../) 对象的底层类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | 用于比较的 [Nullable](../) 对象的常量引用 |

### ReturnValue

如果当前对象表示的值小于或等于指定的 [Nullable](../) 对象表示的值，则为 true；否则为 false

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator<=(const T1\&) const method


通过对这些值应用 [operator<=()](./)，确定当前对象表示的值是否小于或等于指定的值。

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator<=(const T1 &other) const
```


| 参数 | 描述 |
| --- | --- |
| T1 | 用于比较的值的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | const T1\& | 用于比较的值的常量引用 |

### ReturnValue

如果当前对象表示的值小于或等于指定的值，则为 true；否则为 false

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator<=(std::nullptr_t) const method


始终返回 false。

```cpp
bool System::Nullable<T>::operator<=(std::nullptr_t) const
```

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
title: System::Nullable::operator>= 方法
linktitle: operator>=
second_title: Aspose.Font 用于 C++
description: 'System::Nullable::operator>= 方法。通过对这些值应用 operator>=()，确定当前对象表示的值是否大于或等于指定的 Nullable 对象表示的值（C++）。'
type: 文档
权重: 2100
url: /cpp/system/nullable/operator_=/
---
## Nullable::operator>=(const Nullable\<T1\>\&) const method


确定当前对象表示的值是否大于或等于指定的 [Nullable](../) 对象表示的值，方法是对这些值应用 [operator>=()](./)。

```cpp
template<typename T1> bool System::Nullable<T>::operator>=(const Nullable<T1> &other) const
```


| 参数 | 描述 |
| --- | --- |
| T1 | 用于比较的 [Nullable](../) 对象的底层类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | 用于比较的 [Nullable](../) 对象的常量引用 |

### ReturnValue

如果当前对象表示的值大于或等于指定的 [Nullable](../) 对象表示的值，则为 True，否则为 false。

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator>=(const T1\&) const method


确定当前对象表示的值是否大于或等于指定对象表示的值，方法是对这些值应用 [operator>=()](./)。

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator>=(const T1 &other) const
```


| 参数 | 描述 |
| --- | --- |
| T1 | 用于与当前对象表示的值进行比较的底层类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | const T1\& | 用于与当前对象比较的对象的常量引用。 |

### ReturnValue

如果当前对象表示的值大于或等于指定对象表示的值，则为 True，否则为 false。

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator>=(std::nullptr_t) const method


始终返回 false。

```cpp
bool System::Nullable<T>::operator>=(std::nullptr_t) const
```


### ReturnValue

始终为 false。

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
title: System::Nullable::operator|= 方法
linktitle: operator|=
second_title: Aspose.Font 用于 C++
description: 'System::Nullable::operator|= 方法。对当前对象表示的值应用 operator|=()，使用指定的值作为右侧参数（C++）。'
type: 文档
weight: 2200
url: /cpp/system/nullable/operator_=/
---
## Nullable::operator|= method


对当前对象表示的值应用 [operator|=()](./)，使用指定的值作为右侧参数。

```cpp
template<typename T1> std::enable_if<std::is_same<T1, bool>::value, Nullable<T>>::type System::Nullable<T>::operator|=(bool other)
```


| 参数 | 描述 |
| --- | --- |
| T1 | 用于使 SFINAE 工作的模板参数。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | bool | 一个布尔值，用作 [operator 的右侧值 | =()](./) 应用于当前对象表示的值。 |

### ReturnValue

对自身的引用。

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
