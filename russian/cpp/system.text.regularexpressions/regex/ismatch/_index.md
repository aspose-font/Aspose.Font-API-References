---
title: "System::Text::RegularExpressions::Regex::IsMatch метод"
linktitle: "IsMatch"
second_title: "Aspose.Font для C++"
description: "System::Text::RegularExpressions::Regex::IsMatch метод. Проверяет регулярное выражение на соответствие строке в C++."
type: docs
weight: 500
url: /ru/cpp/system.text.regularexpressions/regex/ismatch/
---
## Regex::IsMatch(const String\&, int) method


Сравнивает regex со строкой.

```cpp
bool System::Text::RegularExpressions::Regex::IsMatch(const String &input, int startat=0)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| ввод | const String\& | Целевая строка. |
| startat | int | Начальный индекс. |

### ReturnValue

True, если строка соответствует регулярному выражению, иначе false.

## См. также

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::IsMatch(const String\&, const String\&, RegexOptions, TimeSpan, int) method


Проверяет, соответствует ли строка шаблону.

```cpp
static bool System::Text::RegularExpressions::Regex::IsMatch(const String &input, const String &pattern, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout, int startat=0)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| ввод | const String\& | Входная строка. |
| pattern | const String\& | Шаблон регулярного выражения. |
| options | RegexOptions | Опции сопоставления. |
| matchTimeout | TimeSpan | Тайм‑аут. |
| startat | int | [Match](../../match/) начальная позиция. |

### ReturnValue

True, если найдено совпадение, иначе false.

## См. также

* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
