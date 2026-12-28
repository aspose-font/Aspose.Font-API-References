---
title: "System::String::LastIndexOf yöntemi"
linktitle: "LastIndexOf"
second_title: "Aspose.Font C++ için"
description: "System::String::LastIndexOf yöntemi. C++'da karakter geriye doğru arama."
type: docs
weight: 2400
url: /tr/cpp/system/string/lastindexof/
---
## String::LastIndexOf(char_t) const method


Karakter geriye doğru arama.

```cpp
int System::String::LastIndexOf(char_t value) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | char_t | Aranacak karakter. |

### ReturnValue

[Index](../../index/) of last character position or -1 if not found.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t) const method


Karakter geriye doğru arama.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | char_t | Aranacak karakter. |
| startIndex | int32_t | [Index](../../index/) aramaya başlanacak konum. |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t, int32_t) const method


Karakter geriye doğru arama.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex, int32_t count) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | char_t | Aranacak karakter. |
| startIndex | int32_t | [Index](../../index/) aramaya başlanacak konum. |
| sayım | int32_t | Aranacak karakter sayısı |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, System::StringComparison) const method


Alt dize geriye doğru arama.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| str | const String\& | Aranacak alt dize. |
| startIndex | int | Kaynak dizede aramaya başlanacak konum. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) modu. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Ayrıca Bakınız

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int) const method


Alt dize geriye doğru arama.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex=INT32_MAX) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| str | const String\& | Aranacak alt dize. |
| startIndex | int | Kaynak dizede aramaya başlanacak konum. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, System::StringComparison) const method


Alt dize geriye doğru arama.

```cpp
int System::String::LastIndexOf(const String &str, System::StringComparison comparison_type) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| str | const String\& | Aranacak alt dize. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) modu. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Ayrıca Bakınız

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, int, StringComparison) const method


Alt dize geriye doğru arama.

```cpp
int System::String::LastIndexOf(const String &value, int startIndex, int count, StringComparison comparisonType) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const String\& | Aranacak alt dize. |
| startIndex | int | Kaynak dizede aramaya başlanacak konum. |
| sayım | int | Aranacak karakter sayısı. |
| comparisonType | StringComparison | [Comparison](../../comparison/) modu. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns startIndex+count.

## Ayrıca Bakınız

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
