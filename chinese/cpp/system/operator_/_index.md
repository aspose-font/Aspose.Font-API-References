---
title: "System::operator* 方法"
linktitle: "operator*"
second_title: "Aspose.Font 适用于 C++"
description: "System::operator* 方法。返回一个新的 Decimal 类实例，该实例表示指定值与指定 Decimal 对象所表示的值相乘的结果。"
type: docs
weight: 29500
url: /zh/cpp/system/operator_/
---
## System::operator* method


返回一个新的 [Decimal](../decimal/) 类实例，该实例表示指定值与指定 [Decimal](../decimal/) 对象所表示的值相乘的结果。

```cpp
template<typename T,typename _> Decimal System::operator*(const T &x, const Decimal &d)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | const T\& | 第一个乘数 |
| d | const Decimal\& | 表示第二个乘数的 [Decimal](../decimal/) 对象 |

### ReturnValue

一个新的 [Decimal](../decimal/) 类实例，表示 **x** 与 **d** 所表示的值相乘的结果。

## 另请参阅

* Class [Decimal](../decimal/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
---
title: System::operator< 方法
linktitle: operator<
second_title: Aspose.Font 用于 C++
description: 'System::operator< 方法。确定指定的值是否小于由指定 Nullable 对象表示的值，方法是对这些值应用 operator<()，在 C++ 中。'
type: 文档
weight: 30700
url: /cpp/system/operator_/
---
## System::operator<(const T1\&, const Nullable\<T2\>\&) method


确定指定的值是否小于通过对这些值应用 [operator<()](./) 所得到的、由指定 [Nullable](../nullable/) 对象表示的值。

```cpp
template<typename T1,typename T2> std::enable_if<!IsNullable<T1>::value, bool>::type System::operator<(const T1 &some, const Nullable<T2> &other)
```


| 参数 | 描述 |
| --- | --- |
| T1 | 第一个比较值的类型 |
| T2 | 表示第二个比较值的 [Nullable](../nullable/) 对象的底层类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 一些 | const T1\& | 用于作为第一个比较值的值的常量引用 |
| other | const Nullable\<T2\>\& | 用于作为第二个比较值的值的 [Nullable](../nullable/) 对象的常量引用 |

### ReturnValue

如果第一个比较对象小于第二个比较对象，则为真，否则为假

## 另请参阅

* Class [Nullable](../nullable/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator<(std::nullptr_t, const DateTimeOffset\&) method




```cpp
bool System::operator<(std::nullptr_t, const DateTimeOffset &)
```

## 另请参阅

* Class [DateTimeOffset](../datetimeoffset/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator<(std::nullptr_t, const Nullable\<T\>\&) method


始终返回 false。

```cpp
template<typename T> bool System::operator<(std::nullptr_t, const Nullable<T> &)
```

## 另请参阅

* Class [Nullable](../nullable/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator<(std::nullptr_t, DateTime) method




```cpp
bool System::operator<(std::nullptr_t, DateTime)
```

## 另请参阅

* Class [DateTime](../datetime/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator<(std::nullptr_t, TimeSpan) method




```cpp
bool System::operator<(std::nullptr_t, TimeSpan)
```

## 另请参阅

* Class [TimeSpan](../timespan/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
---
标题: System::operator> 方法
链接标题: operator>
second_title: Aspose.Font 用于 C++
description: 'System::operator> 方法。通过在 C++ 中对这些值应用 operator>()，确定指定的值是否大于由指定的 Nullable 对象表示的值。'
type: 文档
权重: 36200
url: /cpp/system/operator_/
---
## System::operator>(const T1\&, const Nullable\<T2\>\&) method


通过对这些值应用 [operator>()](./)，确定指定的值是否大于由指定的 [Nullable](../nullable/) 对象表示的值。

```cpp
template<typename T1,typename T2> std::enable_if<!IsNullable<T1>::value, bool>::type System::operator>(const T1 &some, const Nullable<T2> &other)
```


| 参数 | 描述 |
| --- | --- |
| T1 | 第一个比较值的类型 |
| T2 | 表示第二个比较值的 [Nullable](../nullable/) 对象的底层类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 一些 | const T1\& | 用于作为第一个比较值的值的常量引用 |
| other | const Nullable\<T2\>\& | 用于作为第二个比较值的值的 [Nullable](../nullable/) 对象的常量引用 |

### ReturnValue

如果第一个比较对象大于第二个比较对象，则为真，否则为假

## 另请参阅

* Class [Nullable](../nullable/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator>(std::nullptr_t, const DateTimeOffset\&) method




```cpp
bool System::operator>(std::nullptr_t, const DateTimeOffset &)
```

## 另请参阅

* Class [DateTimeOffset](../datetimeoffset/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator>(std::nullptr_t, const Nullable\<T\>\&) method


始终返回 false。

```cpp
template<typename T> bool System::operator>(std::nullptr_t, const Nullable<T> &)
```

## 另请参阅

* Class [Nullable](../nullable/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator>(std::nullptr_t, DateTime) method




```cpp
bool System::operator>(std::nullptr_t, DateTime)
```

## 另请参阅

* Class [DateTime](../datetime/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator>(std::nullptr_t, TimeSpan) method




```cpp
bool System::operator>(std::nullptr_t, TimeSpan)
```

## 另请参阅

* Class [TimeSpan](../timespan/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
