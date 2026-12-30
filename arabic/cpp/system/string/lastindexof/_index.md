---
title: "طريقة System::String::LastIndexOf"
linktitle: "LastIndexOf"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::String::LastIndexOf. بحث عكسي عن حرف في C++."
type: docs
weight: 2400
url: /ar/cpp/system/string/lastindexof/
---
## String::LastIndexOf(char_t) const method


بحث عكسي في الحرف.

```cpp
int System::String::LastIndexOf(char_t value) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | char_t | الحرف المراد البحث عنه. |

### ReturnValue

[Index](../../index/) of last character position or -1 if not found.

## انظر أيضًا

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t) const method


بحث عكسي في الحرف.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | char_t | الحرف المراد البحث عنه. |
| startIndex | int32_t | [Index](../../index/) للبدء في البحث عند. |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## انظر أيضًا

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t, int32_t) const method


بحث عكسي في الحرف.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex, int32_t count) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | char_t | الحرف المراد البحث عنه. |
| startIndex | int32_t | [Index](../../index/) للبدء في البحث عند. |
| عدد | int32_t | عدد الأحرف للبحث عبرها |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## انظر أيضًا

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, System::StringComparison) const method


بحث عكسي في الجزء الفرعي.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| str | const String\& | المقطع الفرعي المراد البحث عنه. |
| startIndex | int | الموضع في السلسلة المصدر للبدء في البحث عبره. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) وضع. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## انظر أيضًا

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int) const method


بحث عكسي في الجزء الفرعي.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex=INT32_MAX) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| str | const String\& | المقطع الفرعي المراد البحث عنه. |
| startIndex | int | الموضع في السلسلة المصدر للبدء في البحث عبره. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## انظر أيضًا

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, System::StringComparison) const method


بحث عكسي في الجزء الفرعي.

```cpp
int System::String::LastIndexOf(const String &str, System::StringComparison comparison_type) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| str | const String\& | المقطع الفرعي المراد البحث عنه. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) وضع. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## انظر أيضًا

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, int, StringComparison) const method


بحث عكسي في الجزء الفرعي.

```cpp
int System::String::LastIndexOf(const String &value, int startIndex, int count, StringComparison comparisonType) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | const String\& | المقطع الفرعي المراد البحث عنه. |
| startIndex | int | الموضع في السلسلة المصدر للبدء في البحث عبره. |
| عدد | int | عدد الأحرف للبحث عبرها. |
| comparisonType | StringComparison | [Comparison](../../comparison/) وضع. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns startIndex+count.

## انظر أيضًا

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
