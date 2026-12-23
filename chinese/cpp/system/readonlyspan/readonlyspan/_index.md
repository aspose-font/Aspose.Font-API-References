---
title: "System::ReadOnlySpan::ReadOnlySpan 构造函数"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font 适用于 C++"
description: "System::ReadOnlySpan::ReadOnlySpan 构造函数。构造一个空的只读 span（在 C++ 中）。"
type: docs
weight: 100
url: /zh/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


构造一个空的只读 span。

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## 另请参阅

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


从常规 span 构造只读 span。

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| span | const Span\<T\>\& | 要创建只读视图的 span。 |

## 另请参阅

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


从字符串字面量构造只读 span。

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| 参数 | 描述 |
| --- | --- |
| N | 字面量大小。 |
| T1 | Serice SFINAE 类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 数组 | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | 要创建只读视图的 span。 |

## 另请参阅

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
