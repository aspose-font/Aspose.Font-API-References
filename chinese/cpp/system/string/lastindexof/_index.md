---
title: "System::String::LastIndexOf 方法"
linktitle: "LastIndexOf"
second_title: "Aspose.Font 适用于 C++"
description: "System::String::LastIndexOf 方法。字符向后查找（C++）。"
type: docs
weight: 2400
url: /zh/cpp/system/string/lastindexof/
---
## String::LastIndexOf(char_t) const method


字符向后查找。

```cpp
int System::String::LastIndexOf(char_t value) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | char_t | 要查找的字符。 |

### ReturnValue

[Index](../../index/) of last character position or -1 if not found.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t) const method


字符向后查找。

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | char_t | 要查找的字符。 |
| startIndex | int32_t | [Index](../../index/) 用于指定查找起始位置。 |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t, int32_t) const method


字符向后查找。

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex, int32_t count) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | char_t | 要查找的字符。 |
| startIndex | int32_t | [Index](../../index/) 用于指定查找起始位置。 |
| count | int32_t | 要遍历的字符数 |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, System::StringComparison) const method


子字符串向后查找。

```cpp
int System::String::LastIndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const String\& | 要查找的子字符串。 |
| startIndex | int | 在源字符串中开始查找的位置。 |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) 模式。 |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## 另请参阅

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int) const method


子字符串向后查找。

```cpp
int System::String::LastIndexOf(const String &str, int startIndex=INT32_MAX) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const String\& | 要查找的子字符串。 |
| startIndex | int | 在源字符串中开始查找的位置。 |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, System::StringComparison) const method


子字符串向后查找。

```cpp
int System::String::LastIndexOf(const String &str, System::StringComparison comparison_type) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const String\& | 要查找的子字符串。 |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) 模式。 |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## 另请参阅

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, int, StringComparison) const method


子字符串向后查找。

```cpp
int System::String::LastIndexOf(const String &value, int startIndex, int count, StringComparison comparisonType) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const String\& | 要查找的子字符串。 |
| startIndex | int | 在源字符串中开始查找的位置。 |
| count | int | 要遍历的字符数。 |
| comparisonType | StringComparison | [Comparison](../../comparison/) 模式。 |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns startIndex+count.

## 另请参阅

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
