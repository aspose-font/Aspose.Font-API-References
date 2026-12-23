---
title: "System::String::IndexOf 方法"
linktitle: "IndexOf"
second_title: "Aspose.Font 适用于 C++"
description: "System::String::IndexOf 方法。字符在子串中的前向查找（C++）。"
type: docs
weight: 1500
url: /zh/cpp/system/string/indexof/
---
## String::IndexOf(char_t, int, int) const method


子串中的字符前向查找。

```cpp
int System::String::IndexOf(char_t c, int startIndex, int count) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| c | char_t | 要查找的字符。 |
| startIndex | int | [Index](../../index/) 用于指定查找起始位置。 |
| count | int | 要遍历的字符数。 |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(char_t, int) const method


字符前向查找。

```cpp
int System::String::IndexOf(char_t c, int startIndex=0) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| c | char_t | 要查找的字符。 |
| startIndex | int | [Index](../../index/) 用于指定查找起始位置。 |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, int) const method


子串前向查找。

```cpp
int System::String::IndexOf(const String &str, int startIndex, int count) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const String\& | 要查找的子字符串。 |
| startIndex | int | 在源字符串中开始查找的位置。 |
| count | int | 要遍历的字符数量。 |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, System::StringComparison) const method


子串前向查找。

```cpp
int System::String::IndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const String\& | 要查找的子字符串。 |
| startIndex | int | 在源字符串中开始查找的位置。 |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) 模式。 |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## 另请参阅

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int) const method


子串前向查找。

```cpp
int System::String::IndexOf(const String &str, int startIndex=0) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const String\& | 要查找的子字符串。 |
| startIndex | int | 在源字符串中开始查找的位置。 |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, System::StringComparison) const method


子串前向查找。

```cpp
int System::String::IndexOf(const String &str, System::StringComparison comparison_type) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const String\& | 要查找的子字符串。 |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) 模式。 |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns 0.

## 另请参阅

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, int, System::StringComparison) const method


子串前向查找。

```cpp
int System::String::IndexOf(const String &value, int startIndex, int count, System::StringComparison comparisonType) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const String\& | 要查找的子字符串。 |
| startIndex | int | 在源字符串中开始查找的位置。 |
| count | int | 要遍历的字符数量。 |
| comparisonType | System::StringComparison | [Comparison](../../comparison/) 模式。 |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## 另请参阅

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
