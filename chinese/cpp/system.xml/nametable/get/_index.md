---
title: "System::Xml::NameTable::Get 方法"
linktitle: "获取"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::NameTable::Get 方法。返回在 C++ 中给定数组的指定字符范围内具有相同字符的原子化字符串。"
type: docs
weight: 300
url: /zh/cpp/system.xml/nametable/get/
---
## NameTable::Get(const ArrayPtr\<char16_t\>\&, int32_t, int32_t) method


返回包含与给定数组中指定字符范围相同字符的原子化字符串。

```cpp
const String & System::Xml::NameTable::Get(const ArrayPtr<char16_t> &key, int32_t start, int32_t len) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| key | const ArrayPtr\<char16_t\>\& | 包含要查找名称的字符数组。 |
| 开始 | int32_t | 数组中的零基索引，指定名称的第一个字符。 |
| len | int32_t | 名称中的字符数。 |

### ReturnValue

原子化后的字符串，或如果字符串尚未被原子化则返回 **nullptr**。如果 **len** 为零，则返回 [String::Empty](../../../system/string/empty/)。

## 另请参阅

* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [NameTable](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## NameTable::Get(const String\&) method


返回具有指定值的原子化字符串。

```cpp
const String & System::Xml::NameTable::Get(const String &value) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const String\& | 要查找的名称。 |

### ReturnValue

原子化的字符串对象，或如果字符串尚未被原子化则返回 **nullptr**。

## 另请参阅

* Class [String](../../../system/string/)
* Class [NameTable](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
