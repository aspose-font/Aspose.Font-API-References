---
title: "System::Nullable::operator- 方法"
linktitle: "operator-"
second_title: "Aspose.Font 适用于 C++"
description: "System::Nullable::operator- 方法。在 C++ 中对可空值进行减法。"
type: docs
weight: 1400
url: /zh/cpp/system/nullable/operator-/
---
## Nullable::operator-(const Nullable\<T1\>\&) const method


减去可空值。

```cpp
template<typename T1> System::Nullable<decltype(get_Value() - other.get_Value())> System::Nullable<T>::operator-(const Nullable<T1> &other) const
```


| 参数 | 描述 |
| --- | --- |
| T1 | 右操作数类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | const Nullable\<T1\>\& | 要减去的值。 |

### ReturnValue

减法结果。

## 另请参阅

* Class [Nullable](../)
* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator-(const T1\&) const method


减去可空和非可空值。

```cpp
template<typename T1,typename> Nullable<decltype(get_Value() - other)> System::Nullable<T>::operator-(const T1 &other) const
```


| 参数 | 描述 |
| --- | --- |
| T1 | 右操作数类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | const T1\& | 要减去的值。 |

### ReturnValue

减法结果。

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator-(T1) const method


减去可空和空指针值。

```cpp
template<typename T1,typename> Nullable<T> System::Nullable<T>::operator-(T1) const
```


| 参数 | 描述 |
| --- | --- |
| T1 | 右操作数类型，应为 nullptr_t。 |

### ReturnValue

空的 [Nullable](../) 对象。

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
