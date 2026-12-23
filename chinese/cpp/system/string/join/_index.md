---
title: "System::String::Join 方法"
linktitle: "Join"
second_title: "Aspose.Font 适用于 C++"
description: "System::String::Join 方法。使用字符串作为分隔符在 C++ 中连接数组。"
type: docs
weight: 7400
url: /zh/cpp/system/string/join/
---
## String::Join(const String\&, const ArrayPtr\<SharedPtr\<Object\>\>\&) method


使用字符串作为分隔符连接数组。

```cpp
static String System::String::Join(const String &separator, const ArrayPtr<SharedPtr<Object>> &parts)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| separator | const String\& | 在连接数组元素时放置在它们之间的 [String](../)。 |
| parts | const ArrayPtr\<SharedPtr\<Object\>\>\& | 要连接的 [Array](../../array/) 部分。 |

### ReturnValue

[String](../) representing joint elements.

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [SharedPtr](../../sharedptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const ArrayPtr\<String\>\&, int, int) method


使用字符串作为分隔符连接数组。

```cpp
static String System::String::Join(const String &separator, const ArrayPtr<String> &parts, int startIndex=0, int count=-1)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| separator | const String\& | 在连接数组元素时放置在它们之间的 [String](../)。 |
| parts | const ArrayPtr\<String\>\& | 要连接的 [Array](../../array/) 部分。 |
| startIndex | int | 开始连接的数组的起始索引。 |
| count | int | 要连接的数组元素数量。-1 表示“直到数组结束”。 |

### ReturnValue

[String](../) representing joint array elements.

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const SharedPtr\<System::Collections::Generic::IEnumerable\<String\>\>\&) method


使用字符串作为分隔符连接数组。

```cpp
static String System::String::Join(const String &separator, const SharedPtr<System::Collections::Generic::IEnumerable<String>> &parts)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| separator | const String\& | 在连接数组元素时放置在它们之间的 [String](../)。 |
| 部分 | const SharedPtr\<System::Collections::Generic::IEnumerable\<String\>\>\& | - 部分可枚举对象 |

### ReturnValue

[String](../) representing joint elements.

## 另请参阅

* Typedef [SharedPtr](../../sharedptr/)
* Class [IEnumerable](../../../system.collections.generic/ienumerable/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const System::Details::ArrayView\<String\>\&, int, int) method


使用字符串作为分隔符连接数组。

```cpp
static String System::String::Join(const String &separator, const System::Details::ArrayView<String> &parts, int startIndex=0, int count=-1)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| separator | const String\& | 在连接数组元素时放置在它们之间的 [String](../)。 |
| 部分 | const System::Details::ArrayView\<String\>\& | 用于连接的部件的 ArrayView。 |
| startIndex | int | 开始连接的数组的起始索引。 |
| count | int | 要连接的数组元素数量。-1 表示“直到数组结束”。 |

### ReturnValue

[String](../) representing joint array elements.

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
