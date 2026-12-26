---
title: "System::Xml::NameTable::Add метод"
linktitle: "Сложить"
second_title: "Aspose.Font для C++"
description: "System::Xml::NameTable::Add метод. Атомизирует указанную строку и добавляет её в NameTable в C++."
type: docs
weight: 200
url: /ru/cpp/system.xml/nametable/add/
---
## NameTable::Add(const ArrayPtr\<char16_t\>\&, int32_t, int32_t) method


Атомизирует указанную строку и добавляет её в [NameTable](../).

```cpp
const String & System::Xml::NameTable::Add(const ArrayPtr<char16_t> &key, int32_t start, int32_t len) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| key | const ArrayPtr\<char16_t\>\& | Массив символов, содержащий строку для добавления. |
| start | int32_t | Индекс массива, начинающийся с нуля, указывающий первый символ строки. |
| len | int32_t | Количество символов в строке. |

### ReturnValue

Атомизированная строка или существующая строка, если она уже присутствует в [NameTable](../). Если **len** равно нулю, возвращается [String::Empty](../../../system/string/empty/).

## См. также

* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [NameTable](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## NameTable::Add(const String\&) method


Атомизирует указанную строку и добавляет её в [NameTable](../).

```cpp
const String & System::Xml::NameTable::Add(const String &key) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| key | const String\& | Строка для добавления. |

### ReturnValue

Атомизированная строка или существующая строка, если она уже присутствует в [NameTable](../).

## См. также

* Class [String](../../../system/string/)
* Class [NameTable](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
